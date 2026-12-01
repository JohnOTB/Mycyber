# Apply filters to SQL queries

*Part of the Google Cybersecurity Certificate. The data comes from a practice lab database, and all names and addresses are fictional.*

## Project description
I work as a security professional investigating potential security issues in my organization. Using SQL in MariaDB, I queried the `log_in_attempts` and `employees` tables, applying filters to find suspicious login activity and to identify groups of employees. I used `AND`, `OR`, `NOT`, `LIKE`, and date and time comparisons.

## Retrieve after hours failed login attempts
```sql
SELECT * FROM log_in_attempts WHERE login_time > '18:00' AND success = 0;
```
This returns login attempts after 18:00 (after business hours) that failed (`success = 0`). Times use the 24-hour format, so '18:00' means 6:00 PM, and `>` returns anything later. `AND` requires both conditions to be true. Repeated failed logins outside working hours can signal a brute-force or unauthorized access attempt.



![After hours failed logins](01-after-hours-failed-logins.jpg)



## Retrieve login attempts on specific dates
```sql
SELECT * FROM log_in_attempts WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';
```
Dates use the YYYY-MM-DD format and are written in quotes. `OR` returns attempts made on either date. I used it to review activity on 2022-05-09 and the day before.



![Login attempts on specific dates](02-specific-dates.jpg)



## Retrieve login attempts outside of Mexico
```sql
SELECT * FROM log_in_attempts WHERE NOT country LIKE 'MEX%';
```
`LIKE 'MEX%'` matches any country starting with "MEX", which covers both `MEX` and `MEXICO` in the data. `NOT` excludes those rows, leaving attempts from CAN, USA, CANADA and US.



![Login attempts outside Mexico](03-outside-mexico.jpg)



## Retrieve employees in Marketing
```sql
SELECT * FROM employees WHERE department = 'Marketing' AND office LIKE 'East%';
```
This returns Marketing employees whose office starts with "East", which gave 7 rows. It's useful for finding which machines in the East building need attention.



![Marketing employees in the East building](04-marketing-east.jpg)



## Retrieve employees in Finance or Sales
```sql
SELECT * FROM employees WHERE department = 'Finance' OR department = 'Sales';
```
`OR` returns employees in either department, so I could identify those who need a security update.



![Finance or Sales employees](05-finance-or-sales.jpg)



## Retrieve all employees not in IT
```sql
SELECT * FROM employees WHERE NOT department = 'Information Technology';
```
`NOT` reverses the condition, so this returns every employee whose department is not Information Technology. I used it to get the employees outside IT, for example to identify who needs a security update. The results show the Marketing, Human Resources, Finance and Sales departments, with no IT employees.



![Employees not in IT](06-not-in-it.jpg)



## Summary
I used SQL filters to investigate login activity and identify employee groups. `LIKE` handled patterns such as country and office prefixes, date and time comparisons narrowed the log data, `AND`/`OR` combined conditions, and `NOT` excluded results. These queries help a security team find suspicious logins and decide which employees or machines need action.
