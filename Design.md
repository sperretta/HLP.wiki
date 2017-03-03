# Project Design
**ALL CHANGES TO INTERFACES MUST BE CONFIRMED WITH ANY USERS OF THE INTERFACE BEFORE THE CHANGE IS MADE**

This page will document top level interfaces between the various modules in this project. _Note it is subject to change, but not without confirmation between members._

## Diagram
![Top Level Diagram](https://github.com/sperretta/HLP/blob/feature/docs/top-level/docs/Design-Overview.png)

## Details
| Query Box to Frontend Controller |
| --- |
| Function name: startQuery |
| Input data: Query (in custom language) |
| Input data type: string |
| Return data: None |
| Return data type: N/A |
| Description: Function takes string entered by user in the query box and prepares for data transfer |

| FrontController.startQuery to/from JSON |
| --- |
| Function name: getJSON |
| Input data: Query string |
| Input data type: string |
| Return data: JSON formatted query |
| Return data type: string |
| Description: Converts the string into a JSON formatted string for transmission |

| FrontController.startQuery to FrontController.sendData |
| --- |
| Function name: sendData |
| Input data: Query string |
| Input data type: string |
| Return data: None |
| Return data type: N/A |
| Description: Prepare the data for sending over the TCP connection |

| Frontend Controller to/from Authentication |
| --- |
| Function name: getAuth |
| Input data: \<User Data\> |
| Input data type: TODO |
| Return data: \<Authentication Token\> |
| Return data type: TODO |
| Description: Analyse user details and generate a authentication token for TCP transmission |

| Frontend Controller to/from Frontend TCP |
| --- |
| Function name: dataTransfer |
| Input data: Data to be sent over the network |
| Input data type: string\*\<Authentication Token Type\> *SEE TODO, may be just string* |
| Return data: TODO |
| Return data type: TODO |
| Description: Transmits data over TCP connection including authentication wrapping |

| Frontend TCP to Frontend Controller |
| --- |
| Function name: receiveData |
| Input data: \<Result\> (JSON formatted) |
| Input data type: TODO |
| Return data: None |
| Return data type: N/A |
| Description: Receives and process information returned from the database |

| FrontController.receiveData to/from JSON |
| --- |
| Function name: readJSON |
| Input data: JSON formatted result |
| Input data type: string |
| Return data: Result in normal string form |
| Return data type: string |
| Description: Convert result from JSON string to normal string |

| FrontController.receiveData to FrontController.displayResult |
| --- |
| Function name: displayResult |
| Input data: \<Result\> |
| Input data type: TODO |
| Return data: None |
| Return data type: N/A |
| Description: Send the unencoded data to be processed for output |

| Backend TCP to/from Authentication |
| --- |
| Function name: checkAuth |
| Input data: \<Authentication Token\> |
| Input data type: TODO |
| Return data: Whether query is allowed |
| Return data type: Boolean |
| Description: Checks authentication token for whether the TCP connection is valid |

| Backend TCP to JSON |
| --- |
| Function name: readJSON |
| Input data: JSON formatted query string |
| Input data type: string |
| Return data: None |
| Return data type: N/A |
| Description: Extract query from JSON formatted query string |

| JSON to Tokeniser |
| --- |
| Function name: getTokens |
| Input data: Query string |
| Input data type: string |
| Return data: None |
| Return data type: N/A |
| Description: Convert query string to token list |

| Tokeniser to AST |
| --- |
| Function name: getTree |
| Input data: List of tokens |
| Input data type: Tokeniser.tokens |
| Return data: None |
| Return data type: N/A |
| Description: Convert token list to abstract syntax tree. Notices syntax errors |

| AST to Execution Engine |
| --- |
| Function name: runTree |
| Input data: Abstract Syntax Tree |
| Input data type: AST.node list |
| Return data: None |
| Return data type: N/A |
| Description: Run through tree and evaluate result |

| Execution Engine to JSON |
| --- |
| Function name: getJSON |
| Input data: \<Result\> |
| Input data type: TODO |
| Return data: None |
| Return data type: N/A |
| Description: Returns result of executing |

| JSON to Backend TCP |
| --- |
| Function name: dataTransfer |
| Input data: JSON formatted \<Result\> |
| Input data type: TODO |
| Return data: None |
| Return data type: N/A |
| Description: Send data back over the TCP connection |

| Execution Engine to Backend Controller |
| --- |
| Function name: readData \| writeData |
| Input data: \<Read\|Write Data Request\> |
| Input data type: TODO |
| Return data: \<Data requested/status of write\> |
| Return data type: TODO |
| Description: Requests operation to occur on the database |

| Backend Controller to Save/Load |
| --- |
| Function name: saveTables \| loadTables |
| Input data: TODO |
| Input data type: TODO |
| Return data: TODO |
| Return data type: TODO |
| Description: Save or load data to text files |

### TODO
#### Types
* User Data: Format and F# type
* Authentication Token: Format and F# type
* Result (including JSON formatted form): What format does the connection return - presumably a JSON string, will need to know how to convert this back to a displayable format.
#### Other details
* Is the auth token added to the JSON string? (Decide order of functions, if you call authentication function before the JSON conversion).
* Should dataTransfer return a status to the frontend controller?
* Use save/load database functions to transfer results back from the query engine to the frontend?
* May wrap outputs with error DU
** -This will involve coming up with methods to deal with this as an input to wrap each function with
