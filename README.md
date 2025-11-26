# GoThere: A Remote Access Tool

GoThere is a simple remote access tool written in Go that allows a client to connect to a server through a relay. This is useful for accessing a machine that is behind a firewall or NAT.

## Architecture

The project consists of three components:

*   **Relay:** A publicly accessible server that acts as a middleman between the client and the server. It listens for connections from both and stitches them together.
*   **Server:** The machine you want to access. It connects to the relay and waits for a client to connect.
*   **Client:** The machine you are using to access the server. It connects to the relay and requests a connection to the server.

## Setup and Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/RachidMoysePolania/GoThere.git
    cd GoThere
    ```

2.  **Build the project:**
    ```bash
    go build .
    ```
    This will create a `GoThere` executable in the root directory.

## Usage

### 1. Start the Relay

The relay must be run on a publicly accessible machine.

```bash
./GoThere relay --port <your_port>
```

Replace `<your_port>` with the port you want the relay to listen on (e.g., 8080).

### 2. Start the Server

On the machine you want to access, run the server:

```bash
./GoThere server --relay-address <relay_ip_address> --relay-port <your_port>
```

*   Replace `<relay_ip_address>` with the IP address of your relay server.
*   Replace `<your_port>` with the port the relay is listening on.

When the server starts, it will print a unique server ID to the console. You will need this ID for the client.

### 3. Start the Client

On the machine you want to use to access the server, run the client:

```bash
./GoThere client --relay-address <relay_ip_address> --relay-port <your_port> --target-server-id <server_id>
```

*   Replace `<relay_ip_address>` with the IP address of your relay server.
*   Replace `<your_port>` with the port the relay is listening on.
*   Replace `<server_id>` with the ID of the server you want to connect to.

Once connected, you can type messages in the client's console and they will be sent to the server. The server will echo the messages back to the client.
