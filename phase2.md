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

### Multiple visualisation formats ###

All the `GET` method commands must support the `accept` header, defining the format for the outputted representation:

* `text/plain`- plain text, similar to what was used in the first phase.
* `text/html` - Hypertext Markup Language (HTML).
* `application/json` - JavaScript Object Notation (JSON).

An usage example is `GET /checklists accept:text/html`

If the `accept` header is absent, then the `text/html` format should be used.

The `GET` methods must also support the `file-name` header, defining the file system location for the outputted representation.
If this header is absent, then the representation is written into the standard output.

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

Change the build definition (`build.grade`) so that 
* Upon a successful build task completion the database used for tests is created and initialised on the current machine.
* There is a task `initDb` that initialises that creates and initializes the database used by the application.

Both the application, tests and build definition should obtain the database connection properties from environment variables:

* LS_DBCONN_APP_SQLSRV
* LS_DBCONN_TEST_SQLSRV
* LS_DBCONN_APP_PSQL
* LS_DBCONN_TEST_PSQL

## Delivery date ##

The phase 2 must be delivered until 12 November (end of week 8), via the creation of a 0.2.0 tag on the GitHub repository.