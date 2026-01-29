# Task 7 – SQL Injection using DVWA and Burp Suite

## Objective
To demonstrate SQL Injection vulnerability using DVWA and analyze requests using Burp Suite.

## Tools Used
- DVWA
- XAMPP (Apache + MySQL)
- Burp Suite Community Edition
- Browser (Chrome)

## Environment
- OS: Windows
- Web Server: Apache (XAMPP)
- Database: MySQL
- DVWA Security Level: Low

## Steps Performed

1. Installed and configured DVWA on localhost.
2. Logged in to DVWA using default credentials (admin / password).
3. Navigated to SQL Injection vulnerability page.
4. Tested SQL Injection manually using input payloads.
5. Used Burp Suite to intercept and modify HTTP requests.
6. Verified SQL Injection by comparing TRUE and FALSE conditions.

## Payloads Used

### TRUE Condition
1' OR '1'='1
### FALSE Condition
1' OR '1'='2
## Result
- TRUE condition returned multiple user records.
- FALSE condition returned no results.
- This confirms the SQL Injection vulnerability.

## Conclusion
The application is vulnerable to SQL Injection due to improper input validation. Burp Suite was successfully used to modify and analyze HTTP requests.

## Screenshots
All supporting screenshots are available in the screenshots folder.