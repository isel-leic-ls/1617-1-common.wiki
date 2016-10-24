## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##

### Command request structure ###

On phase 1, the command request structure was composed by three components: method, path and parameters

~~~
{method} {path} {parameters}
~~~

For phase 2, this structure is added with a new _optional_ component, called _headers_, placed after the path and before the parameters


~~~
{method} {path} {headers} {parameters}
~~~

The headers component is composed by a sequence of name-value pairs, where each pair is separated by the '|' character. 
The name is separated from the value by the ':' character.
An example is

~~~
accept:text/plain|accept-language:en-gb
~~~

### Multiple representation formats ###

All the `GET` method commands must support the `accept` header, defining the format for the outputted representation:

* `text/plain`- plain text, similar to what was used in the first phase.
* `text/html` - Hypertext Markup Language (HTML).
* `application/json` - JavaScript Object Notation (JSON).

An usage example is `GET /checklists accept:text/html`

If the `accept` header is absent, then the `text/html` format should be used.

The `GET` methods must also support the `file-name` header, defining the file system location for the outputted representation.
If this header is absent, then the representation is written into the standard output.

#### JSON format ####

The JSON format representations must follow the following format

Checklists sequence

```
  {
    "class": ["checklist", "collection"],
    "properties":{
      "count": 2
    },
    "entities": [
      {
        "class": ["checklist"],
        "properties": {
          "name": "LS phase2",
          "description": "complete LS phase 2",
          "isClosed": false,
          "dueDate": "2016-11-12T23:59:59Z"
        },
      },
      {
        "class": ["checklist"],
        "properties": {
          "name": "LS phase3",
          "description": "complete LS phase 3",
          "isClosed": false,
          "dueDate": "2016-12-10T23:59:59Z"
        }
      }    
    ]  
  }
```

Checklist details

```
  {
    "class": ["checklist"],
    "properties":{
      "name": "LS phase2",
      "description": "complete LS phase 2",
      "isClosed": false,
      "dueDate": "2016-11-12T23:59:59Z"
    },
    "entities": [
      {
        "class": ["task"],
        "properties": {
          "name": "Test on a fresh clone",
          "description": "Clone candidate commit and do gradle build",
          "isClosed": false
        }
      },
      {
        "class": ["task"],
        "properties": {
          "name": "Create tag 0.2.0",
          "description": "Create and push the 0.2.0 into the repo",
          "isClosed": false,
          "dueDate": "2016-11-12T23:59:59Z"
        },
      }         
    ]  
  }
```

The remaining JSON representations must be consistent with these representations.

### Interactive operation ###

If the application is called with empty arguments, then it should enter into an _interactive mode_.
In this mode, the application repeatedly reads a line from the standard input and executes the corresponding command. 
This repetition is stopped by the execution of a command with `EXIT` method.

### Tags ###

A _tag_ represents a label that can be attached to a checklist (e.g. `ISEL`, `personal`, `LS`). The same tag can be associated to multiple checklists. A checklist can have multiple tags. 

The application should support the following additional commands

* `POST /tags` - creates a new tag and returns its identifier, given the following parameters
    * `name` - the tag unique name;
    * `color` - a color to associate with the tag.

* `GET /tags` - returns the list of all tags.

* `DELETE /tags/{gid}` - deletes the tag with `gid` unique identifier.

* `POST /checklists/{cid}/tags` - associate a tag to the `cid` checklist, given the following parameters
    * `gid`- the tag unique identifier.

* `DELETE /checklists/{cid}/tags/{gid}` - deletes the association between the `cid` checklist and the `gid` tag. 

### Additional commands ###

* `OPTIONS /` - presents a list of available commands and their characteristics.

* `EXIT /` - ends the application.

### Build automation and database configuration ###

Add the `initDb` task to the build definition. This task creates and initializes the database used by the application on the current machine.

Change the build definition so that the database used for tests is created and initialised on the current machine before the tests are executed.

Both the application, tests and build definition should obtain the current machine database connection properties from the following environment variables:

* `LS_DBCONN_APP_SQLSRV` - properties for the application database - SQL Server.
* `LS_DBCONN_TEST_SQLSRV` - properties for the test database - SQL Server.
* `LS_DBCONN_APP_PSQL` - properties for the application database - PostgresSQL.
* `LS_DBCONN_TEST_PSQL` - properties for the test database - PostgresSQL.

The properties are represented as a sequence of name value pairs (`name=pair`) separated by ';'. E.g. `Server=myServerAddress;Database=myDataBase;user=myUsername;Password=myPassword;`

## Delivery date ##

The phase 2 must be delivered until 12 November (end of week 8), via the creation of a 0.2.0 tag on the GitHub repository.