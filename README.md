# gRPC Task Manager Demo (Go)

This project is a complete gRPC application built with Go, demonstrating **Unary** and **Server Streaming** RPC patterns. It accompanies the tutorial video: **"gRPC: The Tutorial I Wish I Had"**.

## 🚀 Features

- **Unary RPC:** `CreateTask` - Creates a single task and returns an ID.
- **Server Streaming RPC:** `ListTasks` - Streams tasks from the server to the client one by one.
- **Protobuf Contract:** Strictly typed API definition using Protocol Buffers.

## 🛠 Prerequisites

- **Go** (1.20 or later)
- **Protocol Buffer Compiler** (`protoc`)
- **Go Plugins for protoc:**
  ```bash
  go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
  go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
  ```

## 📂 Project Structure

```
.
├── client/         # gRPC Client implementation
├── server/         # gRPC Server implementation
├── proto/          # Protocol Buffer definitions (.proto files)
├── pb/             # Generated Go code (do not edit manually)
├── go.mod          # Go module definition
└── README.md
```

## ⚙️ Setup & Code Generation

1.  **Clone the repository** (if applicable) and navigate to the project folder.

2.  **Install Go dependencies:**
    ```bash
    go mod tidy
    ```

3.  **(Optional) Regenerate gRPC code:**
    If you modify the `proto/task.proto` file, you need to regenerate the Go files:
    ```bash
    # Make sure the output directory exists
    mkdir -p pb

    # Generate the code
    protoc --go_out=pb --go_opt=paths=source_relative \
           --go-grpc_out=pb --go-grpc_opt=paths=source_relative \
           proto/task.proto
    ```

## 🏃‍♂️ Running the Application

### 1. Start the Server
Open a terminal and run:
```bash
go run server/main.go
```
You should see:
> 2024/02/14 10:00:00 gRPC server is running on :50051

### 2. Run the Client
Open a **new** terminal window and run:
```bash
go run client/main.go
```

The client will:
1.  Connect to the server.
2.  Create a few tasks (Unary calls).
3.  Listen for a stream of all tasks (Server Streaming).

## 🧪 Testing with API Client (Istek)

You can also test the server without the Go client using an API client like **Istek**:

1.  Open Istek.
2.  Select **gRPC** as the protocol.
3.  Enter URL: `localhost:50051`.
4.  **Import Proto:** Select the `proto/task.proto` file from this project.
5.  Select `CreateTask` to add data or `ListTasks` to see the stream.
