# Project Features

This networked calculator includes several key features that make it robust and functional.

### Infix Expression Evaluation
The core of the server is a powerful calculator that correctly evaluates infix mathematical expressions. It uses the **Shunting-yard algorithm** to convert infix notation to postfix notation (Reverse Polish Notation), which is then easily evaluated.

### Supported Operators
The calculator supports the following operators, respecting standard mathematical precedence and associativity:

| Operator | Description      | Associativity |
| :------: | ---------------- | :-----------: |
|   `+`    | Addition         | Left          |
|   `-`    | Subtraction      | Left          |
|   `*`    | Multiplication   | Left          |
|   `/`    | Division         | Left          |
|   `%`    | Modulo           | Left          |
|   `^`    | Power (Exponent) | Right         |
|  `()`    | Parentheses      | N/A           |

### Client-Server Architecture
The application is built on a standard TCP/IP socket-based client-server model. Communication is handled through serialized Java objects for reliability.

### Multi-Client Support
The `CalcServer` is multi-threaded. Each time a new client connects, the server spawns a new `ClientHandler` thread. This allows the server to handle multiple clients simultaneously without blocking.

### Robust Error Handling
The server can detect and report a variety of user errors in the input expression. Instead of crashing, it sends a specific error code back to the client. See the [[Error Codes]] page for a full list.

### Custom Communication Protocol
A clear and simple protocol is defined using `RequestProtocol` and `ResponseProtocol` objects, ensuring that the client and server communicate in a structured way. See the [[Communication Protocol]] page for details.
```