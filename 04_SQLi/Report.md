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

It selects employee information from the `credential` table, using `input_name` and `Hashed_pwd`, which are respectively the string typed in the `USERNAME` field, and the hash (with `sha1`) of the string typed in the `PASSWORD` field.

The authentication fails if there is no match between the two values and the records in the database.

### Task 2.1: SQL Injection Attack from webpage. 

### Task 2.2: SQL Injection Attack from command line. 

### Task 2.3: Append a new SQL statement.

## Task 3: SQLInjection Attack on UPDATE Statement

### Task 3.1: Modify your own salary.

### Task 3.2: Modify other people’ salary. 

### Task 3.3: Modify other people’ password.

## Task 4: Countermeasure — Prepared Statement
