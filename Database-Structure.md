This will be done as a linked list of linked lists. 

The top-level linked list contains the linked lists corresponding to each row, as well as string identifier. Storing the values as options allows us to have rows where only some of the parameters are given. The types accepted are string (up to 255 characters) , byte (8 bit), int (32 bit), float (64 bit), boolean
* The top-level linked list contains the low level linked lists, each of which represents one row of the database. 
* The low-level linked lists is doubly linked, with each node having a pointer to both the next and the previous node.
* The nodes all contain:
    * A string with the name for the parameter (column name)
    * The value, represented as a DU (Int of Option int, String of Option string, etc.)
    * A pointer to the previous node
    * A pointer to the last node

These tables will then be stored in a top-top level linked list, holding all the data of the server. 

To start with, the data will be saved as strings, with each row being a line.

