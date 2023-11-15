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