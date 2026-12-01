---
layout: post
title: Uvicorn Server Behavior - Uvicorn이 하는 일
categories: Python
tags: [Uvicorn]
---

Uvicorn은 connection과 resource 관리에 특히 신경 써서 설계된 [ASGI](https://hyeonsuryu.github.io/python/2026/12/01/ASGI.html) 서버입니다. 서버 쪽이든 client 쪽이든 오류가 났을 때 서버 전체가 죽지 않도록 예외를 처리해주고, 비정상적인 client나 DoS(denial of service) 공격에도 버티는 것을 목표로 합니다. 

---

## 1. HTTP Headers

Uvicorn이 HTTP header를 다루는 규칙은 다음과 같습니다.

| 상황 | 동작 |
|---|---|
| 모든 응답 | `Server`, `Date` header를 자동으로 추가 |
| `Connection: Close` 포함 | 응답 후 connection 종료. 없으면 keep-alive timeout까지 연결 유지 |
| `Content-Length` 포함 | 실제 response body 길이가 header 값과 맞는지 검사하고, 다르면 error 발생 |
| `Content-Length` 없음 | **chunked encoding** 사용, 필요하면 `Transfer-Encoding` header 설정 |
| `Transfer-Encoding` 포함 | `Content-Length`는 무시 |

HTTP header는 원래 case-insensitive지만, Uvicorn은 response header를 **항상 소문자로만** 보냅니다.

### response body 길이와 Content-Length를 검증하는 이유

HTTP/1.1에서는 요청을 보낼 때 마다 연결을 생성하는 불필요한 동작을 줄이기 위해, `keep-alive`를 사용합니다. `keep-alive`는 `timeout`이 지나거나 최대 요청 횟수에 도달하기 전 까지 TCP 연결을 계속해서 연결합니다. 이는 한번의 연결에 여러 데이터가 전송됨을 의미하며, TCP 방식은 stream 방식으로 데이터를 전송하기 때문에 서로 다른 데이터를 구분하는 데에 `Content-Length`가 사용됩니다. `Content-Length`가 잘 못 계산된 경우 데이터를 구분할 수 없기 때문에, Uvicorn이 사전에 문제를 방지하기 위하여 길이를 검증합니다.  

### Content-Length가 없는 경우

`Content-Length`를 사용하지 않는 경우, body를 chunk로 나누고, 조각마다 길이를 붙여서 전송하는 `chunked encoding` 방식을 사용합니다. 길이가 0인 chunk가 body의 종료를 의미합니다. LLM 스트리밍, 실시간 로그, 큰 CSV 생성 및 전송은 데이터의 생성과 전송이 동시에 이루어집니다. 이런 경우 파일의 길이를 미리 알 수 없기 때문에 `chunked encoding` 방식을 사용합니다. `chunked encoding` 방식을 사용하는 경우 이를 `Transfer-Encoding` header를 설정하여 client에게 알립니다.


---

## 2. Flow Control

![Uvicorn_flow_control](/assets/images/Uvicorn_flow_control_infographic.png)

Flow control은 한쪽이 상대가 처리할 수 있는 속도보다 빠르게 데이터를 보낼 때, 대량의 데이터가 transport에 buffering되지 않게 막아 줍니다.

### Flow Control이 필요한 이유

transport는 Uvicorn과 네트워크(socket) 사이의 asyncio 계층입니다. 이 위치에 버퍼가 존재하여 양쪽의 속도 차이를 완충해줍니다. 그러나 속도 차이가 있는 상황에서 전송이 지속되는 경우 버퍼의 크기가 과도하게 커질 수 있고, OOM으로 인한 장애로 이어질 수 있습니다. DoS 공격은 이 점을 이용하기도 합니다.

### Write flow control

write buffer가 **high water mark**를 넘으면, buffer가 **low water mark** 아래로 비워질 때까지 ASGI `send`가 반환되지 않습니다. 애플리케이션이 너무 빨리 쓰면 자연스럽게 기다리게 되는 구조입니다.

### Read flow control

buffering된 request body가 high water mark에 도달하면 Uvicorn은 transport에서 읽기를 **일시 중지**합니다. 읽기는 애플리케이션이 `receive`를 호출하거나 응답이 전송된 뒤에 다시 시작됩니다.

#### 읽기를 일시 중지하면 Buffer가 비워지지 않는 것이 아닌가요?

서버에서 데이터를 수신하는 경우 데이터가 읽는 단계는 2개가 존재합니다.  
1. socket 읽기  
  Uvicorn이 kernel에서 데이터를 꺼내 buffer에 저장
2. receive()  
  app이 Uvicorn buffer에서 데이터를 꺼내 사용  

Read flow control에서 일시 정지하는 행위는 socket 읽기 입니다. 즉, Uvicorn buffer를 더이상 늘리지 않고 데이터가 소모되기를 기다리며 추가로 오는 데이터는 kernel의 TCP receive buffer에 저장됩니다. 이 buffer까지 데이터가 차면 TCP가 client에게 데이터 전송을 멈추도록 제어합니다. Flow Control이 TCP와 Uvicorn에서 모두 수행되는 것으로 이해할 수 있습니다.

---

## 3. Request / Response Body

### Response completion

응답을 보낸 뒤에는 남은 request body를 더 이상 buffering하지 않습니다. 이후의 `receive` 호출은 `http.disconnect` 메시지를 반환합니다.

read flow control과 함께 쓰이므로, **request body를 읽지 않고 응답하는 경우에도 많은 양의 데이터가 memory로 흘러들지 않습니다.**

### `Expect: 100-Continue`

client는 request body를 업로드하기 전에 서버의 확인을 받으려고 `Expect: 100-Continue` header를 보낼 수 있습니다. 서버가 요청을 받을 의향이 있을 때만 큰 body를 보내기 위한 장치입니다.

- Uvicorn은 ASGI 애플리케이션이 실제로 `receive`를 호출해 body를 읽으려 할 때만 `100 Continue`를 보냅니다.
- ⚠️ proxy가 이 header를 전달하지 않을 수도 있습니다. 특히 **Nginx는 기본적으로 request body를 buffering**하고, upstream으로 header를 넘기는 대신 `100 Continue`를 직접 보냅니다.

### HEAD requests


`HEAD` 요청은 body 없이 header만 달라는 요청입니다.  애플리케이션은 `HEAD`를 `GET`과 똑같이 처리하는 편이 좋습니다. 그래야 동일한 header가 응답되고, header를 바꾸는 ASGI middleware도 똑같이 동작합니다. 이를 위해 Uvicorn이 response body를 제거합니다.

- 예외: 큰 파일 다운로드를 제공한다면 `HEAD`에는 response header만 만드는 것을 고려할 수 있습니다.

---

## 4. Timeouts

| Timeout | 기본값 | 설명 |
|---|---|---|
| **Keep-Alive** | 5초 | 요청과 요청 사이에 이 시간 안에 새 데이터가 오지 않으면 connection을 끊음 |

---

## 5. Resource Limits

| 옵션 | 기본값 | 설명 |
|---|---|---|
| `--limit-concurrency` | `None` | 허용할 동시 task 또는 open connection의 최대 수. 넘으면 새 요청에 `503 Service Unavailable` 응답 |
| `--backlog` | `2048` | worker가 accept하기 전까지 OS가 socket accept queue에 보관할 최대 connection 수. listening socket의 `listen()` 호출에 그대로 전달 |
| `--limit-max-requests` | `None` | process 종료 전까지 처리할 최대 HTTP 요청 수. process manager와 함께 쓰면 장시간 실행되는 process의 memory leak 영향을 줄일 수 있음 |

`--limit-concurrency`를 서버가 감당할 수 있는 값으로 설정해 두면, 트래픽이 크게 몰려도 resource 사용량을 안정적으로 유지할 수 있습니다.

---

### `--limit-concurrency` vs `--backlog`

쉽게 오해하기 쉬운 내용
> `--limit-concurrency`로 거절된 요청이 `--backlog`에 쌓였다가 나중에 처리된다.  

[위 문단](#읽기를-일시-중지하면-Buffer가-비워지지-않는-것이-아닌가요?)에서, 데이터는 2 단계를 거친다고 설명했습니다. `--limit-concurrency`와 `--backlog` 옵션은 각각의 단계에 적용되는 제한입니다. 즉 두 옵션은 다른 계층에서 동작하며 직접적으로 상호작용하지 않습니다.

#### `--limit-concurrency`: application-level gate

`--limit-concurrency`는 connection이 accept된 이후 HTTP request header를 모두 수신한 시점에 적용되는 제한입니다. 자세한 작동 방식은 다음과 같습니다. 

- request header를 모두 받은 시점에 open connection 수 또는 진행 중인 request/response task의 count가 limit에 도달했는지 검사합니다.
- 두 count에는 현재 요청을 처리하는 connection/task도 포함됩니다. 또한 idle 상태의 keep-alive connection도 open connection 수에 포함됩니다.  
- 도달했다면 **즉시 `503`** 으로 응답합니다. queue에 넣거나 자리가 날 때까지 기다리지 않습니다.
- 검사는 connection이 accept된 *뒤에* 실행되므로, connection 자체의 accept를 막지는 않습니다. 그건 `--backlog`의 역할입니다.

#### `--backlog`: OS-level socket setting

`--backlog`은 소켓 단계에서 부터 제한되는 옵션입니다. 자세한 작동 방식은 아래와 같습니다.  

- kernel의 **accept queue** 크기를 제한합니다. TCP handshake는 끝났지만 worker가 아직 `accept()`하지 않은 connection들이 여기에 있습니다.
- Uvicorn은 새 connection을 적극적으로 accept하기 때문에, 평소에는 이 queue가 거의 비어 있고 설정 효과도 잘 드러나지 않습니다.
- 요청이 크게 몰려 accept보다 connection 유입이 빠를 때만 영향이 있습니다.
- queue가 가득 차면 kernel이 새 연결 시도를 받지 않고, client는 `503`이 아니라 **connection failure나 timeout**을 보게 됩니다(TCP는 보통 재시도합니다).
- `--backlog`는 worker가 최종적으로 처리할 connection 수를 제한하지 않고, **accept되지 않은 채 동시에 대기할 수 있는 수**만 제한합니다.

#### 예시

느린 애플리케이션에서 `--limit-concurrency 5`를 설정하고 동시 요청이 한꺼번에 몰리면, limit을 넘은 요청은 **거의 즉시 `503`** 을 받습니다. backlog에 보관됐다가 나중에 처리되지 않습니다.

초과 부하를 **queueing**하고 싶다면 Uvicorn 앞에 **reverse proxy(예: nginx)** 를 두거나 **worker를 늘려 scale out**해야 합니다.

```
[Client] ──TCP handshake──▶ [Kernel accept queue]  ← --backlog (OS 계층)
                                    │ accept()
                                    ▼
                          [Uvicorn worker]
                                    │ header 수신 완료
                                    ▼
                    limit 도달? ── yes ──▶ 즉시 503   ← --limit-concurrency (앱 계층)
                         │ no
                         ▼
                  [ASGI application]
```

---

## 6. Server Errors

server error는 `error` log level로 기록됩니다.  
모든 logging은 기본적으로 `stdout`으로 출력됩니다.

### Exceptions

ASGI 애플리케이션에서 exception이 발생했고 아직 응답을 보내지 않았다면 `500 Server Error`를 보냅니다.  
Uvicorn은 ASGI 애플리케이션에서 status code와 header를 **받는 즉시 전송**합니다. 그래서 애플리케이션이 `200 OK`로 Response Start 메시지를 보낸 *뒤에* exception이 나도, 응답은 **`200 OK`로 나갑니다.**

### Invalid responses

Uvicorn은 ASGI 애플리케이션이 올바른 순서로 메시지를 보내는지 검사하고, 그렇지 않으면 error를 발생시킵니다. 다음 경우가 포함됩니다.

- 응답을 아예 보내지 않은 경우
- 응답을 일부만 보낸 경우
- 잘못된 메시지 순서

---

## 7. Graceful Process Shutdown

graceful shutdown은 에러가 발생한 경우 서버를 통제된 방식으로 종료하는 것을 의미합니다. graceful shutdown은 특히 **재시작 구간**에서 중요합니다. 이때 필요한 단계는 다음과 같습니다.

1. 기존 socket에서 listen하는 새 server process를 여러 개 띄워 들어오는 요청을 처리합니다.
2. 이전 server process가 기존 socket에서 listen하지 않도록 멈춥니다.
3. HTTP 응답을 기다리고 있지 않은 connection은 닫고, 나머지 connection은 HTTP 응답이 끝날 때까지 기다립니다.
4. background task가 끝날 때까지 기다립니다. 예를 들어 ASGI 애플리케이션이 HTTP 응답은 보냈지만 asyncio task는 아직 끝나지 않은 경우입니다.

Uvicorn은 connection을 제대로 마무리하고 모든 task가 끝나도록 shutdown을 graceful하게 처리합니다. shutdown 중에도 응답과 task는 **설정된 timeout 안에** 완료되어야 합니다.

---

## 8. HTTP Pipelining

![HTTP1.1_pipelining](/assets/images/http1.1_pipelining.png)

HTTP/1.1은 하나의 connection에서 응답을 받기 전에 여러 요청을 보내는 pipelining을 지원합니다. 서버는 pipelining을 지원해야 하지만, 지금은 구현상 문제를 일으킨다는 인식이 일반적입니다. 브라우저에서는 켜져 있지 않고, 중간 proxy에서도 켜져 있지 않을 수 있습니다.

Uvicorn은 pipelining을 **실용적으로** 지원합니다.

- pipelining된 요청은 queue에 쌓고 transport 읽기를 일시 중지합니다.
- 각 응답이 차례대로 처리될 때까지 다음 pipelining 요청은 처리하지 않습니다.

---

## 핵심 요약

- **Header**: `Content-Length`가 없으면 chunked encoding을 쓰고, response header는 항상 소문자입니다.
- **Flow control**: high/low water mark로 read와 write 양쪽의 buffering을 제한합니다.
- **Body**: 응답 후 남은 body는 버리고 `receive`는 `http.disconnect`를 반환합니다. `100 Continue`는 `receive`를 호출할 때만 보냅니다.
- **Concurrency vs backlog**: `--limit-concurrency`는 앱 계층에서 즉시 `503`을 반환하고, `--backlog`는 OS 계층의 accept queue입니다. 거절된 요청이 backlog에 쌓이지 **않습니다.**
- **Exception**: status code가 이미 전송됐다면 exception이 나도 바뀌지 않습니다.
- **Shutdown**: 진행 중인 응답과 background task가 끝날 때까지 기다립니다(timeout 내).

## 참고문헌
- [Server Behavior - Uvicorn](https://uvicorn.dev/server-behavior/)
- James F. Kurose, Keith W. Ross, *컴퓨터 네트워킹: 하향식 접근*, 제8판