<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Supported commands](#supported-commands)
  - [General commands](#general-commands)
  - [Database-specific commands](#database-specific-commands)
    - [MySQL](#mysql)
    - [Exasol](#exasol)
    - [Oracle](#oracle)
<!-- END doctoc -->


You can use special commands in the [SQL Editor](SQL-Editor).  

> These commands are executed on DBeaver's side, not on the server-side.

## Supported commands

DBeaver supports the following commands:

### General commands

| Command                            | Description                                                                                                                                                                                                                  |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `@ai message` ![](images/commercial.png 'Available only in PRO')    | Sends a natural-language message to the AI Assistant. The AI processes the message and generates an appropriate SQL query or action based on your input. For more details, see [AI command](AI-command).                  |
| `@set var = value`                 | Sets a script variable.<br/> You can use expressions as a value. Variables can be used as SQL queries input parameters. For more information, see [Dynamic parameter bindings](SQL-Execution#dynamic-parameters-binding). |
| `@unset var`                       | Unsets a script variable.                                                                                                                                                                                                    |
| `@echo message`                    | Prints message to output log. You can use a macro in a message (for example `${var}`).                                                                                                                                       |
| `@include fileName`                | - Executes a specified file name,<br/> - Can be used in scripts, <br/> - Opens a new SQL console with the specified file and processes SQL queries as in a regular SQL editor.                                               |
| `@export { ... }`                  | Opens the data transfer wizard with predefined settings. For more information, see [Export command](Export-Command).                                                                                                      |
| `@pause message` ![](images/commercial.png 'Available only in PRO') | Displays a message and waits for the user to press Enter.                                                                                                                                                                    |
| `@accept var` ![](images/commercial.png 'Available only in PRO')    | Reads user input and saves it into a variable.                                                                                                                                                                               |

You can use multiline commands by enclosing them in `@@`.

> **Example**: `@@set var = 'long multiline value' @@`

### Database-specific commands

#### MySQL

| Command           | Description                                                                                                                                                                              |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `source fileName` | 	Executes a SQL script from a file in MySQL CLI syntax. For details, see [MySQL documentation for `source` command](https://dev.mysql.com/doc/refman/8.4/en/mysql-batch-commands.html).  |

#### Exasol

| Command               | Description                                                                                                                                                                                                                            |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `define var = value`  | Declares and assigns a variable in Exasol EXAPlus syntax. For details, see [Exasol documentation for `DEFINE`](https://docs.exasol.com/db/latest/connect_exasol/sql_clients/exaplus_cli/alphabeticallistofexapluscommands/define.htm). |

#### Oracle

> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), and [Ultimate](Ultimate-Edition.md) editions only.

| Command       | Description                                                                                                                                                                                                                                                     |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Pause`/`Pau` | Displays a message and waits for the user to press Enter. Skips prompt if no text is provided. For details, see [Oracle documentation for `PAUSE` command](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/PAUSE.html).                     |
| `Accept`      | Reads user input and saves it into a variable. Supports datatypes, formats, defaults, prompts, and hidden input. For details, see [Oracle documentation for `ACCEPT` command](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/ACCEPT.html). |