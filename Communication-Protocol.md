# Communication Protocol

The client and server communicate by sending serialized Java objects over a TCP socket. Two main classes define the protocol: `RequestProtocol` and `ResponseProtocol`.

## Client to Server (`RequestProtocol`)

The client sends `RequestProtocol` objects to the server. There are two types of requests.

#### 1. Calculate Expression (`CALC`)
This is the primary request type, used to ask the server to evaluate an expression.

*   **Option:** `Option.CALC`
*   **Payload:** A `String` containing the mathematical expression to be evaluated.
*   **Created via:** `RequestProtocol.createCalculate(expression)`

#### 2. End Connection (`END`)
This request is sent when the user types `bye`, signaling to the server that the client is disconnecting.

*   **Option:** `Option.END`
*   **Payload:** None.
*   **Created via:** `RequestProtocol.createEnd()`


## Server to Client (`ResponseProtocol`)

The server sends `ResponseProtocol` objects in response to a `CALC` request. There are two types of responses.

#### 1. Success (`SUCCESS`)
This response is sent when the expression was evaluated successfully.

*   **Status:** `Status.SUCCESS`
*   **Payload:** A `String` containing the calculated result.
*   **Created via:** `ResponseProtocol.createSuccess(answer)`

#### 2. Error (`ERROR`)
This response is sent if the expression could not be evaluated due to an error.

*   **Status:** `Status.ERROR`
*   **Payload:** An `ErrorCode` enum that specifies the type of error.
*   **Created via:** `ResponseProtocol.createError(errorCode)`