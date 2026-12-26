# Web SQL Injection Lab
SQL Injection (SQLi) is a code injection technique and common weakness in web applications, it exploits vulnerabilities in the interface between web applications and database servers.
SQLi happens whenever untrusted user input is taken in by a program and directly incorporated into a dynamically generated SQL query that gets executed.

This lab reports the execution of the "SQL Injection Attack Lab", in which there is a web application vulnerable to SQLi presenting the most common mistakes in developing such a web application.

The web application made to be attacked represent a simple employee management application.
There are two kinds of roles:
 * Administrator: privilege role and can manage all employees’ profile information
 * Employee: normal role and can view or update his/her own profile information.

The structure of the database before the attack is the following:

![Database Presentation](imgs/database_content.png)

The Lab is divided in different tasks, which can be further divided in multiple steps.

## Task 1: Get Familiar with SQL Statements

The first task is made to gain confidence with SQL commands using the lab database.

After loading the given database, the actual task requires to print all the information of the employee Alice.

Solution:

`SELECT * FROM credential WHERE Name='Alice';`

Using this command, all profile information of Alice are printed:

![Task 1 solution](imgs/alice_information.png)

## Task 2: SQL Injection Attack on SELECT Statement

In this task there is the actual SQL injection attack, through malicious SQL statements, an attacker can steal information or modify the database.

For the task it is used the login page from [www.seed-server.com](http://www.seed-server.com/):

![Login page](imgs/login_page.png)

By looking at the image, it is clear that authentication is performed by using Username & Password of the employees.

The authentication uses `unsafe_home.php` PHP code, the lab presents the following snippet of code that shows how users are authenticated:

![Authentication snippet 1](imgs/snippet1.png)
![Authentication snippet 2](imgs/snippet2.png)

It selects employee information from the `credential` table, using `input_uname` and `hashed_pwd`, which are respectively the string typed in the `USERNAME` field, and the hash (with `sha1`) of the string typed in the `PASSWORD` field.

The authentication fails if there is no match between the two values and the records in the database.

### Task 2.1: SQL Injection Attack from webpage. 

The task is to log into the web application as the administrator from the login page, to see the information of all the employees.

The username is known, `admin`, but the password is unknown.

Solution: Username: `admin' -- ` Password: ` `

To bypass the authentication mechanism without knowing the administrator's password, the payload `admin' -- ` was entered in the username field, leaving the password field empty. The single quote (') prematurely terminates the username string inside the SQL query, while the double hyphen followed by a space (`-- `) comments out the remainder of the query. As a result, the application executes a modified query that ignores the password verification (`and Password='$hashed_pwd'`) and grants access as the `admin` user.

![Solution task 2.1](imgs/task_2.1.png)

### Task 2.2: SQL Injection Attack from command line. 

The goal of this task is the same of the previous task, but without using the webpage.

Following the guide, the choice was to use command line tool `curl`, which can send HTTP requests; the HTTP request example provided a useful blueprint for the solution, the example is:

`$ curl ’www.seed-server.com/unsafe_home.php?username=alice&Password=11’`

Were used also the other information given by the guide:
*  Put the URL and the parameters between a pair of single quotes to include multiple parameters in an HTTP request
*  Encode special characters properly:
   * single quote: `%27`
   * white space: `%20`

Solution: `$ curl.exe "http://www.seed-server.com/unsafe_home.php?username=admin%27%20--%20&Password="`

The command leverages the solution found in the previous task, encoding special characters as instructed. 

![Command task 2.2](imgs/command_task_2.2.png)
![Solution task 2.2](imgs/result_task_2.2.png)

### Task 2.3: Append a new SQL statement.

The task is to use the SQL injection attack to turn one SQL statement into two, with the second one being the update or delete statement. It is said in advance that there is a countermeasure that prevents running two SQL statements in this attack.

The already known uneffective command is: `admin'; DROP TABLE credential; -- `, chosen for a catastrophic emphasis on the possibility of such an attack.

![Solution task 2.3](imgs/result_task_2.3.png)

In the error message it can also be seen a password hash, that is the hash of the empty space, since the field PASSWORD in the login page was left empty.

![Hash of empty space](imgs/emptyHash.png)

The countermeasure preventing this attack from modifying the database is built directly into PHP's mysqli extension.

The application sends the query to the MySQL server using the `$conn -> query($sql)` method. By design, `mysqli::query()` only permits the execution of a single SQL statement per call and rejects multiple statements separated by a semicolon. Because of this restriction, the database did not interpret the `;` as the end of the authentication `SELECT` statement and the start of a new `DROP TABLE` statement, returning a syntax error instead.

It would have worked if the query would have used the `mysqli::multi_query()` function, made for executing multiple statements at once.

[PHP Multiple Statements manual](https://www.php.net/manual/en/mysqli.quickstart.multiple-statement.php)
[PHP multi-query manual](https://www.php.net/manual/en/mysqli.multi-query.php)

![Countermeasure](imgs/countermeasure.png)


## Task 3: SQLInjection Attack on UPDATE Statement

### Task 3.1: Modify your own salary.

### Task 3.2: Modify other people’ salary. 

### Task 3.3: Modify other people’ password.

## Task 4: Countermeasure — Prepared Statement
