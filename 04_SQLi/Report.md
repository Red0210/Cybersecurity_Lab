# Report SQL Injection

## Web SQL Injection Lab [seedlab](https://seedsecuritylabs.org/Labs_20.04/Web/Web_SQL_Injection/)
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

### Task 1: Get Familiar with SQL Statements

The first task is made to gain confidence with SQL commands using the lab database.

After loading the given database, the actual task requires to print all the information of the employee Alice.

<ins>Solution:</ins> 

`SELECT * FROM credential WHERE Name='Alice';`

Using this command, all profile information of Alice are printed:

![Task 1 solution](imgs/alice_information.png)

### Task 2: SQL Injection Attack on SELECT Statement

In this task there is the actual SQL injection attack, through malicious SQL statements, an attacker can steal information or modify the database.

For the task it is used the login page from [www.seed-server.com](http://www.seed-server.com/):

![Login page](imgs/login_page.png)

By looking at the image, it is clear that authentication is performed by using Username & Password of the employees.

The authentication uses `unsafe_home.php` PHP code, the lab presents the following snippet of code that shows how users are authenticated:

![Authentication snippet 1](imgs/snippet1.png)
![Authentication snippet 2](imgs/snippet2.png)

It selects employee information from the `credential` table, using `input_uname` and `hashed_pwd`, which are respectively the string typed in the `USERNAME` field, and the hash (with `sha1`) of the string typed in the `PASSWORD` field.

The authentication fails if there is no match between the two values and the records in the database.

#### Task 2.1: SQL Injection Attack from webpage. 

The task is to log into the web application as the administrator from the login page, to see the information of all the employees.

The username is known, `admin`, but the password is unknown.

<ins>Solution:</ins>

Username: `admin' -- ` Password: ` `

To bypass the authentication mechanism without knowing the administrator's password, the payload `admin' -- ` was entered in the username field, leaving the password field empty. The single quote (') prematurely terminates the username string inside the SQL query, while the double hyphen followed by a space (`-- `) comments out the remainder of the query. As a result, the application executes a modified query that ignores the password verification (`and Password='$hashed_pwd'`) and grants access as the `admin` user.

![Solution task 2.1](imgs/task_2.1.png)

#### Task 2.2: SQL Injection Attack from command line. 

The goal of this task is the same of the previous task, but without using the webpage.

Following the guide, the choice was to use command line tool `curl`, which can send HTTP requests; the HTTP request example provided a useful blueprint for the solution, the example is:

`$ curl 'www.seed-server.com/unsafe_home.php?username=alice&Password=11'`

Were used also the other information given by the guide:
*  Put the URL and the parameters between a pair of quotes to include multiple parameters in an HTTP request
*  Encode special characters properly:
   * single quote: `%27`
   * white space: `%20`

<ins>Solution:</ins>

`$ curl.exe "http://www.seed-server.com/unsafe_home.php?username=admin%27%20--%20&Password="`

The command leverages the solution found in the previous task, encoding special characters as instructed. 

![Command task 2.2](imgs/command_task_2.2.png)
![Solution task 2.2](imgs/result_task_2.2.png)

#### Task 2.3: Append a new SQL statement.

The task is to use the SQL injection attack to turn one SQL statement into two, with the second one being the update or delete statement. It is said in advance that there is a countermeasure that prevents running two SQL statements in this attack.

The already known uneffective command is: `admin'; DROP TABLE credential; -- `, chosen for a catastrophic emphasis on the possibility of such an attack.

![Solution task 2.3](imgs/result_task_2.3.png)

In the error message it can also be seen a password hash, that is the hash of the empty space (truncated of the last two values), since the field PASSWORD in the login page was left empty.

![Hash of empty space](imgs/emptyHash.png)

The countermeasure preventing this attack from modifying the database is built directly into PHP's mysqli extension.

The application sends the query to the MySQL server using the `$conn -> query($sql)` method. By design, `mysqli::query()` only permits the execution of a single SQL statement per call and rejects multiple statements separated by a semicolon. Because of this restriction, the database did not interpret the `;` as the end of the authentication `SELECT` statement and the start of a new `DROP TABLE` statement, returning a syntax error instead.

It would have worked if the query would have used the `mysqli::multi_query()` function, made for executing multiple statements at once.

[PHP Multiple Statements manual](https://www.php.net/manual/en/mysqli.quickstart.multiple-statement.php)
[PHP multi-query manual](https://www.php.net/manual/en/mysqli.multi-query.php)

![Countermeasure](imgs/countermeasure.png)


### Task 3: SQLInjection Attack on UPDATE Statement

In this part of the lab, the focus is about vulnerabilities regarding `UPDATE` statements, it is highlighted how the damage can be severe, since the attackers can modify the database.

To do so the Edit Profile page is exploited; this page is available after the login, and the SQL `UPDATE` query is given in the guide:

![Update Query](imgs/updateQuery.png)

In addition, the guide informs that salaries are stored in a column called `salary`.


#### Task 3.1: Modify your own salary.

As shown in the Edit Profile page, employees can only update
their nicknames, emails, addresses, phone numbers, and passwords; changing salaries is not possible.

The task is to increase the salary by exploiting the SQL injection vulnerability in the
Edit-Profile page.

<ins>Solution:</ins>

`evilAlice', salary=100001 WHERE name='Alice';-- `

The payload, through the profile edit page, was injected into the `NickName` input field. Because the backend concatenates user input directly into an `UPDATE` statement, the single quote (`'`) prematurely closes the nickname string, allowing an extra assignment (`, salary=100001`) to be appended to the `SET` clause. The `WHERE name='Alice'`; clause ensures that only Alice's record is updated and terminates the statement, while the trailing `-- ` (double hyphen followed by a space) comments out the remainder of the original SQL query to prevent syntax errors.

Note: `evilAlice` is not necessary in order of the attack to work.

![Task 3.1 attack](imgs/task_3.1_editPage.png)

&nbsp;

![Task 3.1 result](imgs/task_3.1.png)


#### Task 3.2: Modify other people’ salary. 

To modify the salary of a different employee than the one used for the attack, the payload is very similar:

<ins>Solution:</ins>

`', salary=1 WHERE name='Boby';-- `


![Task 3.2 result](imgs/task_3.2.png)

#### Task 3.3: Modify other people’ password.

The last task requires to change the password of the profile modified in the previous task, in order to being able to log in that account.

The information given is that the database stores the hash value of passwords instead of the plaintext password string.

<ins>Solution:</ins>

`', Password=sha1('ihateboby') WHERE name='Boby'; -- `

Using the same logic of the previous tasks, instead of using `salary`, it is used the column `Password`, and the assigned value is the hash (using SHA1, as specifiee in the lab) of the chosen new password.

### Task 4: Countermeasure — Prepared Statement

As seen in the tasks, the problem of SQL injection vulnerability is the failure to separate code from data. The difference is lost when the SQL statement is sent to the database, and to solve this problem there is the possibility to use <ins>prepared statements</ins>.

When the SQL server receives a query, it goes through the following phases:
1. Parsing and Normalization: checks syntax and semantics.
2. Compilation: converts SQL keywords into a machine-readable format.
3. Optimization: chooses and caches the best execution plan.
4. Execution: runs the compiled query.

Prepared statements come into play between compilation and execution. The query is pre-compiled once with empty placeholders for data; user input is then inserted directly into these placeholders and sent to the execution engine without being compiled. Because of this, any malicious SQL code inside the input is treated simply as data, neutralizing SQL injection attacks.

The guide shows how to use prepared statement to rewrite the code that is vulnerable to SQL
injection attacks:

1. Vulnerable code

![Vulnerable code](imgs/ps_ex1.png)

2. Safe code

![Safe code](imgs/ps_ex2.png)

Prepared statements split the process into two steps:
* Prepare: Only the SQL code structure is sent to the database, using question marks (`?`) as placeholders for the data.
* Bind: The actual values are sent separately using `bind_param()` and bound strictly as data. In the first argument `"is"`, "`i`" specifies an integer (`$id`) and "`s`" specifies a string (`$pwd`).

#### Task

The goal is to modify the SQL query in `unsafe.php`, that is vulnerable, using the prepared statement, in order for the program to be safe from SQLi attacks.

To check the validity of the solution, is assumed (as the guide instructs) to have as statement:

`SELECT * from credential
WHERE name=’$name’ and password=’$pwd’;`

and injection string:

`' or 1=1;#`

<ins>Solution:</ins>

The first step was to open the terminal inside the www-10.9.0.5 container, then using `cat unsafe.php`, the code was firstly inspected to assess the PHP script:

![unsafe.php assessment 1](imgs/task_4_before1.png)

&nbsp;

![unsafe.php assessment 2](imgs/task_4_before2.png)

The vulnerable query is the one after the comment:

`// do the query`

After using the command `nano unsafe.php` the query was changed from vulnerable:

![Vulnerable query](imgs/task_4_before_edit.png)

To safe, using prepared statement:

![Safe query](imgs/task_4_after_edit.png)

Then to test the new version of `unsafe.php` was tested on [http://www.seed-server.com/defense/](http://www.seed-server.com/defense/). The SQLi was tried not only with the payload `' or 1=1;#`, but also with the one used in the previous tasks `alice' -- `:

Unsuccessful SQLi:

![Test 1](imgs/task_4.0.png)

&nbsp;

![Test 2](imgs/task_4.1.png)

&nbsp;

![Test 3](imgs/task_4.2.png)

&nbsp;

Legitimate:

![Test 4](imgs/task_4.3.png)

&nbsp;

![Test 5](imgs/task_4.4.png)


As shown in the screenshots, attempting an SQL injection with the payload `' or 1=1;#` `alice' -- ` returns no data from the database, because the prepared statement treats the entire input strictly as plain text rather than executable SQL code. Conversely, providing valid credentials (`alice` with the correct password `seedalice`) still successfully retrieves the employee's record, confirming that the vulnerability has been mitigated without breaking normal functionality.

### Results

All the tasks of the lab have been completed, the instruction of the Lab were clear and with the information and the examples given (primarily the examples), there hasn't been any particular issues.

This activity clearly showed the danger of SQL injections, not only for the results obtained through these attacks but also for the simplicity of the payloads used to perform SQLi.

The presence of the task 4 was particularly interesting for the possibility to actually secure version of the attacked database, having also a focus on the defence perspective, and not only showcasing the vulnerability from an attacker perspective.

## OWASP Juice Shop Challenges

This section reports the performed SQLi challenges available on OWASP Juice Shop. 

### Database Schema

#### Task: <ins>Exfiltrate the entire DB schema definition via SQL Injection.</ins>

In order to perform this task, a vulnerability had to be found, to do so, the HTTP History on Burp was used to check the HTTP requests during a normal usage,
the vulnerability was located in the search functionality: the application passes the input to the `q` parameter in the REST API endpoint:

![OWASP challenge 1-1](imgs/Juice1_01.png)

&nbsp;

![OWASP challenge 1-2](imgs/Juice1_02.png)

&nbsp;

Normally, the page for searching for something would be: `http://localhost:3000/#/products/search?q=berry`, but this query works, client-side, and filters all the data obtained with the request above, without communicating with the server. 

In order to send the request to the server, the URL is: `http://localhost:3000/rest/products/search?q=berry`, so there is an actual request, and the server returns JSON data:

![OWASP challenge 1-3](imgs/Juice1_03.png)

&nbsp;

![OWASP challenge 1-4](imgs/Juice1_04.png)

&nbsp;

Obtaining this result on the browser:

![OWASP challenge 1-5](imgs/Juice1_05.png)

&nbsp;

The next step was to understand what DBMS is used for OWASP Juice Shop, by provoking an error in the login page:

![OWASP challenge 1-6](imgs/Juice1_06.png)

&nbsp;

The following packet was analyzed on the HTTP History on Burp:

![OWASP challenge 1-7](imgs/Juice1_07.png)

&nbsp;

Discovering that SQLite was used.

In order to complete the challenge, the number of columns returned by the original SQL query had to be found, by looking at the JSON data it was visible that there were 10 fields.
Since products data are expected, the `UNION` operator is used, in order to obtain the data from another table, `'))` is used to close the open string literal and parentheses of the original backend query,​ permitting the attacker to break out of the intended search logic, since the original product query returns 10 columns, a matching number of placeholder values are used to respect this value.

To confirm that 10 is the number of columns, a query that uses 10 placeholder values is firstly used: `localhost:3000/rest/products/search?q=')) UNION SELECT 1, 2, 3, 4, 5, 6, 7, 8, 9, 10--`

![OWASP challenge 1-8](imgs/Juice1_10.png)

&nbsp;

After confirming the number of columns, the last value was replaced with `sql` and adding `FROM sqlite_schema`, that is SQLite's built-in catalog table that stores the schema definitions (tables, indexes, views, and triggers—excluding itself) for a database.

The resulting URL is: `localhost:3000/rest/products/search?q=')) UNION SELECT 1, 2, 3, 4, 5, 6, 7, 8, 9, sql FROM sqlite_schema--`

![OWASP challenge 1-9](imgs/Juice1_11.png)

&nbsp;

Completing the challenge.

### User Credentials

#### Task: <ins>Retrieve a list of all user credentials via SQL Injection.</ins>

To complete this challenge, it was useful to search in the results, obtained from the previous challenge, for a table regarding the users; such table, `Users`, was found:

![OWASP challenge 2-1](imgs/Juice2_01.png)

&nbsp;

Obtaining all information needed to complete the challenge: a similar payload was used: `localhost:3000/rest/products/search?q=')) UNION SELECT 1, 2, 3, 4, 5, 6, 7, 8, email, password FROM Users--`

retreiving all user credentials:

![OWASP challenge 2-1](imgs/Juice2_02.png)

&nbsp;

Completing the challenge.

### Results

Both challenges were completed.

These two challenges provided a clear example of In-band SQL injection, specifically a  Union-based attack.

The different steps of the attack were clearly separated: finding the vulnerability, discovering which DBMS was in use, determining how many columns were returned by the original query and creating the actual payload.

Both challenges derived from the same root cause: user input passed to the `q` parameter is concatenated directly into the backend SQL query, without the use of parameterized queries or input sanitization. This allow attackers to alter the structure and logic of the original query, ultimately enabling arbitrary read access to the database.

The impact of this vulnerability is important: it allowed the exfiltration of the database schema, and then to retrieve the user credentials; all of that without requiring any authentication.
