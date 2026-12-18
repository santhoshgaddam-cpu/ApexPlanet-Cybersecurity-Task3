# Activity 1: SQL Injection

## Objective
To identify and understand SQL Injection vulnerabilities using Damn Vulnerable Web Application (DVWA) and demonstrate prevention using Prepared Statements.

## Tools Used
1. Kali Linux
2. DVWA
3. Nginx
4. MariaDB
5. PHP
6. Firefox Browser

## Activities Performed
1. Configured DVWA in the local Kali Linux environment.
2. Set the DVWA security level to Low.
3. Tested normal database input.
4. Performed a Boolean-based SQL Injection experiment.
5. Studied database information exposure using UNION-based SQL Injection.
6. Implemented a PHP example using Prepared Statements.

## Security Findings
Improper handling of user input can allow SQL queries to be manipulated. This may result in unauthorized access to database information.

## Prevention
Prepared Statements with parameterized queries help prevent SQL Injection by separating SQL commands from user input.

## Conclusion
The practical demonstrated how SQL Injection vulnerabilities can affect web applications. It also provided an understanding of secure database programming using Prepared Statements.
