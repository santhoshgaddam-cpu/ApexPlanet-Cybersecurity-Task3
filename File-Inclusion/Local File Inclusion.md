# Local File Inclusion (LFI) – Security Testing Report

## 1. Introduction

Local File Inclusion (LFI) is a web application vulnerability that occurs when an application allows users to access local server files through an improperly validated file path.

An attacker may manipulate file parameters to access files outside the intended directory. This can expose sensitive information, configuration files, and other server resources.

This practical was performed in a controlled DVWA (Damn Vulnerable Web Application) lab environment using Kali Linux.

## 2. Objectives

- Understand the concept of Local File Inclusion.
- Identify LFI vulnerabilities in a web application.
- Test file inclusion behavior in DVWA.
- Understand the security risks associated with LFI.
- Study methods to prevent Local File Inclusion attacks.

## 3. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Testing Application | DVWA |
| Web Server | Apache / configured local web server |
| Browser | Firefox |
| Testing Environment | Localhost |
| Security Level | Record the DVWA security level used |

## 4. Tools Used

- Kali Linux
- DVWA
- Firefox Browser
- Apache Web Server
- Burp Suite (optional)

## 5. Practical Procedure

### Step 1: Open DVWA

1. Start the Kali Linux machine.
2. Start the required web server and database services.
3. Open Firefox.
4. Access the locally installed DVWA application.
5. Log in using the configured DVWA credentials.

### Step 2: Open File Inclusion

1. Navigate to the DVWA dashboard.
2. Select the File Inclusion module.
3. Observe how the application loads different pages.
4. Examine the page parameter used by the application.

### Step 3: Test Local File Inclusion

1. Select a normal page through the application.
2. Observe the URL and page parameter.
3. In the authorized DVWA lab, test whether the application accepts an unexpected local file path.
4. Observe the server response.
5. Record whether the application displays the requested file or blocks the request.

### Step 4: Analyse the Result

Check whether:

- The application validates the requested file.
- Unexpected file paths are accepted.
- Files outside the intended directory can be accessed.
- Error messages reveal server directory information.

## 6. Security Risks

Successful LFI exploitation may result in:

- Unauthorized access to local files.
- Exposure of sensitive configuration information.
- Disclosure of application source code.
- Exposure of credentials stored in accessible files.
- Further compromise if additional vulnerabilities are present.

## 7. Mitigation Techniques

The following security practices help prevent LFI:

1. Avoid directly using user input in file paths.
2. Use an allowlist of permitted files.
3. Validate and normalize file paths.
4. Restrict file access to a dedicated application directory.
5. Apply proper file permissions.
6. Disable unnecessary remote file inclusion features.
7. Avoid displaying detailed server errors to users.

## 8. Conclusion

Local File Inclusion is a serious web application security vulnerability that can expose sensitive server-side information.

Through this practical, I studied how file inclusion works and how improper input validation can create security risks.

I also learned that allowlisting, secure file handling, and proper access restrictions are important techniques for preventing LFI attacks.

## 9. Evidence and Screenshots

Add your actual practical screenshots below:

- Screenshot 1: DVWA File Inclusion module.
- Screenshot 2: Attack Demo.
