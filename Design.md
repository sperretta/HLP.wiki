# Project Design
**ALL CHANGES TO INTERFACES MUST BE CONFIRMED WITH ANY USERS OF THE INTERFACE BEFORE THE CHANGE IS MADE**

This page will document top level interfaces between the various modules in this project. _Note it is subject to change, but not without confirmation between members._

## Internal _Database Backend_ Interfaces
| Name | Data: _Type_ | Description of data | Purpose of interface |
| ---- | ------------ | ------------------- | -------------------- |

## Internal _Query Engine_ Interfaces
| Name | Data: _Type_ | Description of data | Purpose of interface |
| ---- | ------------ | ------------------- | -------------------- |

## Internal _Web Frontend_ Interfaces
| Name | Data: _Type_ | Description of data | Purpose of interface |
| ---- | ------------ | ------------------- | -------------------- |

## _Database Backend_ and _Query Engine_ Interfaces
| Name | Data: _Type_ | Description of data | Purpose of interface |
| ---- | ------------ | ------------------- | -------------------- |

## _Database Backend_ and _Web Frontend_ Interfaces
Probably none.

## _Query Engine_ and _Web Frontend_ Interfaces
| Name | Data: _Type_ | Description of data | Purpose of interface |
| ---- | ------------ | ------------------- | -------------------- |

## To be added
Note: May wrap outputs with error DU
		This will involve coming up with methods to deal with this as an input to wrap each function with

Query box to Frontend controller:
	Function name: TODO
	Data: string
	Description: Takes string entered by user and prepares for data transfer
	
Frontend controller to JSON:
	Function name: TODO
	Data: string
	Description: Takes string and converts to JSON string
	
JSON to frontend controller:
	Function name: N/A (returned data)
	Data: string
	Description: JSON string converted from query
	
Frontend controller to authentication:
	Function name: TODO
	Data: <User data>
	Description: Requests authtoken to send data
	
Authentication to frontend controller:
	Function name: N/A (returned data)
	Data: <Auth token>
	Description: Returned authtoken is user is valid
	
Frontend controller to TCP (frontend):
	Function name: TODO
	Data: <Wrapped JSON string with auth token>
	Description: JSON data with authentication wrapping is sent to be sent over a network
	
TCP (backend) to authentication:
	Function name: TODO
	Data: <Auth token>
	Description: Checks auth token for valid query
	
Execution engine to TCP (backend):
	Function name: TODO
	Data: <Result>
	Description: Sends data to be returned, TCP server returns data to other side
		
TCP (backend) to tokeniser:
	Function name: Tokeniser.getTokens
	Data: string
	Description: Converts a query string into a list of tokens
	
Tokeniser to Parser:
	Function name: AST.getTree
	Data: Token.content list
	Description: Converts a list of tokens to an abstract syntax tree. Notices syntax errors
	
Parser to Execution Engine:
	Function name: TODO
	Data: AST.node
	Description: Runs through an AST and evaluates result
	
Execution Engine to JSON (to frontend):
	Function name: TODO
	Data: <Result>
	Description: Returns result of executing

Execution Engine to Backend Controller:
	Function name: TODO
	Data: <Request>
	Description: Requests data from the backend

Backend Controller to Save/Load:
	Function name: TODO
	Data: <Database structure>
	Description: Saves data to text files

Backend Controller to Execution Engine:
	Function name: N/A (Return from call for data)
	Data: <Queried data>
	Description: Returns data (or error) requested by execution engine