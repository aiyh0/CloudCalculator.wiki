# Welcome to the Networked Calculator Wiki!

This project is a client-server application written in Java that allows for the remote evaluation of mathematical expressions. The server can handle multiple clients concurrently, and it uses a robust protocol to communicate requests and results.

## Overview

The application consists of two main parts:

*   **`CalcServer`**: A multi-threaded server that listens for client connections. When a client connects, the server receives a mathematical expression, evaluates it using the Shunting-yard algorithm, and sends back the result or an error code.
*   **`CalcClient`**: A command-line client that connects to the server. Users can type mathematical expressions, send them for calculation, and view the results.

This wiki provides all the necessary documentation to understand, run, and potentially extend the project.

## Quick Links

*   [[How to Run]] - Get started with compiling and running the server and client.
*   [[Features]] - A detailed look at the project's capabilities.
*   [[Communication Protocol]] - An explanation of how the client and server communicate.
*   [[Error Codes]] - A list of possible errors and their meanings.