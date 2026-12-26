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
Using:
`SELECT * FROM credential WHERE Name='Alice';`
all the profile information of Alice are printed:
![Task 1 solution](imgs/database_content.png)
