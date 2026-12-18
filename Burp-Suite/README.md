# Burp Suite – Web Application Security Testing

## 1. Introduction
Burp Suite is a web application security testing tool used to identify vulnerabilities in web applications. It helps security testers intercept, inspect, and modify HTTP requests and responses.

As part of ApexPlanet Internship Task 3, Burp Suite was used to understand how web application requests work and how security testing can be performed in a controlled lab environment.

## 2. Objectives
- Understand the Burp Suite interface.
- Intercept HTTP requests and responses.
- Analyze login requests.
- Modify HTTP request parameters in a controlled environment.
- Understand the Intruder tool and basic fuzzing.
- Identify possible web application security weaknesses.

## 3. Tools and Environment
- Operating System: Kali Linux
- Security Tool: Burp Suite
- Vulnerable Application: DVWA
- Browser: Firefox
- Testing Environment: Localhost

## 4. Activities Performed

### Activity 1: Intercepting HTTP Requests
- Opened Burp Suite.
- Configured the browser to use Burp Proxy.
- Enabled request interception.
- Accessed the DVWA application.
- Observed HTTP requests and responses.

### Activity 2: Analyzing Login Requests
- Accessed the DVWA login page.
- Submitted test credentials.
- Intercepted the login request.
- Examined request parameters and HTTP methods.
- Studied how login information is transmitted.

### Activity 3: Modifying HTTP Requests
- Examined intercepted requests.
- Modified selected parameters in the authorized local testing environment.
- Forwarded the modified requests.
- Observed how the application responded.

### Activity 4: Burp Suite Intruder
- Opened the Intruder tool.
- Selected request parameters for testing.
- Learned how payload positions work.
- Studied how Intruder can automate parameter testing.

## 5. Screenshots

Suggested screenshots:
1. Burp Suite main dashboard.
2. Login request analysis.
3. Burp-3-Intruder-Results.
4. Modified request and response.
5. Security-Analysis.
6. Security-Analysis.
7. Apache-Configuration.
8. Verified-Response.

## 6. Security Observations
- HTTP requests may contain sensitive application parameters.
- Improper input validation can introduce security vulnerabilities.
- Weak authentication mechanisms may expose applications to attacks.
- Automated testing can help identify unexpected application behavior.

## 7. Mitigation Techniques
- Use HTTPS to protect data in transit.
- Implement secure authentication.
- Validate and sanitize user inputs.
- Apply proper session management.
- Implement rate limiting.
- Avoid exposing sensitive information in HTTP responses.

## 8. Conclusion
Burp Suite provided practical knowledge of HTTP request interception, request analysis, parameter modification, and automated security testing. This activity helped develop an understanding of web application security testing and common security weaknesses.

**Internship:** ApexPlanet Software Pvt. Ltd.  
**Task:** Task 3 – Web Application Security  
**Tool:** Burp Suite
