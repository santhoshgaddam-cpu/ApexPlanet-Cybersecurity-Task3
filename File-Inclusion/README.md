# File Inclusion Vulnerability Testing

## 1. Introduction
File Inclusion is a web application vulnerability that occurs when an application improperly handles user-supplied file paths. Attackers may exploit this weakness to access sensitive files or include unauthorized files on a web server.

This practical activity was performed using **Damn Vulnerable Web Application (DVWA)** in a controlled Kali Linux lab environment.

## 2. Objectives
- Understand File Inclusion vulnerabilities.
- Learn about Local File Inclusion (LFI).
- Understand Remote File Inclusion (RFI).
- Identify security weaknesses in web applications.
- Learn prevention and mitigation techniques.

## 3. Types of File Inclusion

### A. Local File Inclusion (LFI)
LFI occurs when an application allows users to access files stored on the local server by manipulating file path parameters.

**Objective:** Understand how improper file path validation can expose sensitive local files.

### B. Remote File Inclusion (RFI)
RFI occurs when an application includes files from an external server without proper validation.

**Objective:** Understand the risks of allowing untrusted external file inclusion.

## 4. Tools and Environment
- Operating System: Kali Linux
- Vulnerable Application: DVWA
- Web Server: Apache
- Browser: Firefox
- Testing Environment: Local Virtual Machine

## 5. Testing Methodology
1. Started the Kali Linux environment.
2. Opened the DVWA web application.
3. Logged in to the DVWA dashboard.
4. Navigated to the File Inclusion vulnerability section.
5. Examined how the application handles file path parameters.
6. Performed LFI testing in the controlled lab.
7. Examined RFI behavior where supported by the configuration.
8. Recorded observations and screenshots.

## 6. Security Risks
- Unauthorized access to local files.
- Exposure of sensitive configuration information.
- Disclosure of application source code.
- Possible remote code execution in vulnerable configurations.

## 7. Mitigation Techniques
- Avoid directly using user input in file inclusion functions.
- Use an allowlist of permitted files.
- Validate and sanitize file paths.
- Disable remote file inclusion in PHP configuration.
- Apply least-privilege permissions.
- Keep web server and application software updated.

## 8. Screenshots
Practical screenshots are stored in the `Screenshots/` directory.

| Screenshot | Description |
|---|---|
| LFI-Test.png | CSRF-2-Normal-Password-Changeg |
| LFI-attack demo.png |CSRF-3-Attack-Demonstration |


## 9. Conclusion
This activity helped develop an understanding of Local File Inclusion and Remote File Inclusion vulnerabilities. It demonstrated how improper file path handling can expose web applications to security risks.

The practical also highlighted the importance of input validation, secure file handling, allowlisting, and proper server configuration.

## 10. Learning Outcome
- Understood LFI and RFI vulnerabilities.
- Learned how file inclusion weaknesses can affect web applications.
- Practiced vulnerability testing in a controlled environment.
- Understood basic prevention and mitigation methods.

---
**Internship:** ApexPlanet Software Pvt. Ltd.  
**Task:** Task 3 – Web Application Security  
**Activity:** File Inclusion Attacks  
**Environment:** Kali Linux + DVWA
