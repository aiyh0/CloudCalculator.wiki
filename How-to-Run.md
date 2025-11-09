# How to Run the Application

Follow these steps to compile and run the calculator server and client.

### Prerequisites

You must have a Java Development Kit (JDK) installed on your machine. You can verify this by running:
```bash
java -version
```

### Step 1: Compile the Code

1.  Navigate to the root directory of the project in your terminal.
2.  Compile all the Java source files. Assuming your `.java` files are in a `src` directory, run the following command:

```bash
# This command compiles all .java files in the src directory and places the .class files in a bin directory.
javac -d bin src/*.java
```

### Step 2: Run the Server

The server must be running before any clients can connect.

1.  From the project's root directory, run the `CalcServer`:

```bash
# The -cp flag tells Java to look for class files in the 'bin' directory.
java -cp bin CalcServer
```
2.  The server will start and listen for connections on port `9999`. You will not see any further output until a client connects.

### Step 3: Run the Client

You can run one or more clients in separate terminal windows.

1.  Open a new terminal and navigate to the project's root directory.
2.  Run the `CalcClient`:

```bash
java -cp bin CalcClient
```
3.  The client will attempt to connect to the server. If successful, you will see a `Connected to Server` message.
4.  You can now type mathematical expressions (e.g., `(5 + 3) * 2`) and press Enter. The server's response will be printed.
5.  To disconnect the client, type `bye` and press Enter.

### Client Configuration (Optional)

The `CalcClient` will try to read the server's host and port from a file named `src/server_info.dat`.
*   The first line of this file should be the host (e.g., `127.0.0.1`).
*   The second line should be the port (e.g., `9999`).

If this file is not found or cannot be read, the client will default to connecting to `localhost:9999`.
```