### Welcome to the Colud-Calculator wiki!

+ Purpose
  + Code (Client, Server)
    + Description (Requirement, Protocol)


# Purpose

Cloud-Calculator
Implement a network application using a Server-Client architecture to perform simple arithmetic calculations.

# Code
## Client code
        int serverPort = 6789;

        try (
            // Create and connect a socket
            Socket socket = new Socket(serverIP, serverPort);
            // Reader to receive data from the server
            BufferedReader reader = new BufferedReader(new InputStreamReader(socket.getInputStream()));
            // Writer to send data to the server
            PrintWriter writer = new PrintWriter(socket.getOutputStream(), true);
            // Reader to get user input
            BufferedReader userInput = new BufferedReader(new InputStreamReader(System.in))
        ) {
            // Get user input and send it to the server
            System.out.print("Enter an expression (e.g., ADD/SUB/MUL/DIV:integer:integer): ");
            String userInputStr = userInput.readLine();
            writer.println(userInputStr);

            // Receive and print the server's response
            String response = reader.readLine();
            if (response == null) {
                // Print a message if the server connection is closed
                System.out.println("Server connection has been closed.");
            } else {
                // Print the server response
                System.out.println("Server response: " + response);
            }
        } catch (IOException e) {
            // Print exception information if an I/O error occurs
            e.printStackTrace();
        }
    }


## Server code

    public static void main(String[] args) {
        // Default server port and IP address
        int port = DEFAULT_PORT;
        String serverIP = DEFAULT_SERVER_IP;

        // Load server info from configuration file if it exists
        try {
            BufferedReader configReader = new BufferedReader(new FileReader("server_info.dat"));
            serverIP = configReader.readLine();
            port = Integer.parseInt(configReader.readLine());
            configReader.close();
        } catch (IOException e) {
            // Use default values if the configuration file doesn't exist
            System.out.println("Using default server information.");
        }

        try (ServerSocket serverSocket = new ServerSocket(port)) {
            // Display server information upon successful startup
            System.out.println("Server is running at " + serverIP + ":" + port + " port.");

            // Create a thread pool to handle client requests
            ExecutorService executorService = Executors.newFixedThreadPool(10);

            while (true) {
                // Accept a new client connection
                Socket clientSocket = serverSocket.accept();
                System.out.println("New client connected: " + clientSocket.getInetAddress().getHostAddress());

                // Delegate client handling to a new thread in the pool
                executorService.execute(new ClientHandler(clientSocket));
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    static class ClientHandler implements Runnable {
        private Socket clientSocket;

        public ClientHandler(Socket clientSocket) {
            this.clientSocket = clientSocket;
        }

        @Override
        public void run() {
            try (
                // Input and output streams for communication with the client
                BufferedReader reader = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));
                PrintWriter writer = new PrintWriter(clientSocket.getOutputStream(), true);
            ) {
                // Read the client's input
                String input = reader.readLine();

                if (input != null) {
                    try {
                        // Parse and process the input
                        String[] tokens = input.split(":");
                        int code = 200; // Default status code (OK)
                        String semantic = "OK"; // Default meaning
                        double result = 0.0;

                        if (tokens.length != 3) {
                            throw new IllegalArgumentException(); // Incorrect number of arguments
                        }

                        String operation = tokens[0];
                        double operand1 = Double.parseDouble(tokens[1]);
                        double operand2 = Double.parseDouble(tokens[2]);

                        if (operand1 >= 0 && operand2 >= 0) { // Allow only positive operands
                            switch (operation) {
                                case "ADD":
                                    result = operand1 + operand2;
                                    break;
                                case "SUB":
                                    result = operand1 - operand2;
                                    break;
                                case "MUL":
                                    result = operand1 * operand2;
                                    break;
                                case "DIV":
                                    if (operand2 != 0) {
                                        result = operand1 / operand2;
                                    } else {
                                        code = 400; // Division by zero code
                                        semantic = "Division by zero"; // Meaningful error description
                                    }
                                    break;
                                default:
                                    code = 400; // Invalid operator code
                                    semantic = "Invalid operator"; // Meaningful error description
                                    break;
                            }
                        } else {
                            code = 400; // Negative operands code
                            semantic = "Negative operands are not allowed"; // Meaningful error description
                        }

                        // Send the response back to the client
                        writer.println("RESPONSE:" + code + ":" + result + ":" + semantic);
                    } catch (NumberFormatException e) {
                        // Handle invalid operands
                        int code = 400; // Invalid operands code
                        String semantic = "Invalid operands"; // Meaningful error description
                        writer.println("RESPONSE:" + code + ":0.0:" + semantic);
                    } catch (IllegalArgumentException e) {
                        // Handle incorrect number of arguments
                        int code = 400; // Incorrect number of arguments code
                        String semantic = "Incorrect: Too many arguments"; // Meaningful error description
                        writer.println("RESPONSE:" + code + ":0.0:" + semantic);
                    }
                }
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }

# Description

## Requirement 
 • Requirement 1: Server-Client Communication <br/>

Implement client and server programs using the JAVA Socket API. The client should connect to the server and receive arithmetic expressions from the user. The entered expressions are then transmitted to the server, calculated, and the results are sent back to the client for output. <br/> <br/>
• Requirement 2: Support for Multiple Clients <br/>
Utilize threads to implement the server, enabling it to concurrently handle multiple client connections. <br/> <br/>
• Requirement 3: Application Layer Protocol Definition <br/>

Define an ASCII-based message format for communication. Establish a protocol for command/response interactions. <br/> <br/>
• Requirement 4: Exception Handling <br/>

Implement exception handling for cases such as division or multiplication by zero and handling scenarios where more than three operands are entered.

## Protocol 

You have defined a simple ASCII-based custom protocol for communication between the client and server, specifically designed for arithmetic operations. Here's a summary of the protocol:

You have defined a simple ASCII-based custom protocol for communication between the client and server, specifically designed for arithmetic operations. Here's a summary of the protocol:

**Request Format (Client to Server):**
```
<OPERATION>:<OPERAND1>:<OPERAND2>
```
- `<OPERATION>`: A string representing the arithmetic operation to be performed (ADD, SUB, MUL, DIV).
- `<OPERAND1>`: The first operand in floating-point format.
- `<OPERAND2>`: The second operand in floating-point format.

For example, to request a server-side addition operation, the client can send a message like `ADD:10:20`.

**Response Format (Server to Client):**
```
RESPONSE:<CODE>:<RESULT>:<SEMANTIC>
```
- `<CODE>`: Server response status code.
- `<RESULT>`: The result of the arithmetic operation in floating-point format.
- `<SEMANTIC>`: A meaningful description or error message related to the response.

For instance, in case of a division by zero error, the server might respond with `RESPONSE:400:0:Division by zero`, and in the case of successful operation, it could be `RESPONSE:200:46.0:OK`.




