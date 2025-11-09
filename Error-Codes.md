# Error Codes

If the server fails to parse or evaluate an expression, it sends back a `ResponseProtocol` with a status of `ERROR` and one of the following error codes.

| Error Code                  | Cause                                                               | Example Expression |
| --------------------------- | ------------------------------------------------------------------- | ------------------ |
| `DIVIDE_BY_ZERO`            | The expression attempts to divide a number by zero.                 | `10 / 0`           |
| `INVALID_TOKEN`             | The expression contains an invalid number, operator, or character.  | `5 + 2a`           |
| `MISSING_OPERAND`           | An operator is missing one of its required operands.                | `5 *` or `+ 2`     |
| `MISSING_OPERATOR`          | Two numbers appear consecutively without an operator between them.    | `5 3 + 2`          |
| `MISMATCHING_PARENTHESIS`   | The expression has an unclosed or unopened parenthesis.             | `(5 + 3` or `5 + 3)`|