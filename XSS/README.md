# Cross-Site Scripting (XSS) – Web Application Security

## 1. Introduction

Cross-Site Scripting (XSS) is a web application security vulnerability that allows attackers to inject malicious scripts into web pages viewed by other users.

These scripts usually run in the victim's browser and may be used to steal session information, modify webpage content, or perform unauthorized actions.

This practical was performed using **Damn Vulnerable Web Application (DVWA)** in a controlled Kali Linux lab environment.

## 2. Objectives

- Understand the concept of Cross-Site Scripting.
- Perform Stored XSS testing.
- Perform Reflected XSS testing.
- Observe how injected JavaScript executes in a browser.
- Understand XSS prevention techniques.
- Learn the importance of input validation and output encoding.

## 3. Lab Environment

| Component | Description |
|---|---|
| Operating System | Kali Linux |
| Vulnerable Application | DVWA |
| Testing Tool | Mozilla Firefox |
| Programming Language | JavaScript |
| Security Testing | Manual XSS Testing |
| Environment | Local Lab Environment |

## 4. Types of XSS Tested

### 4.1 Stored Cross-Site Scripting

Stored XSS occurs when malicious input is saved on the web server, such as in a database, and executes whenever another user visits the affected page.

**Testing Procedure:**
1. Open DVWA in the browser.
2. Navigate to the XSS (Stored) section.
3. Enter a test input containing JavaScript.
4. Submit the input.
5. Observe whether the browser executes the script.
6. Record the result with a screenshot.

**Observation:**

The test demonstrates how untrusted user input can be stored and executed when proper output encoding is missing.

### 4.2 Reflected Cross-Site Scripting

Reflected XSS occurs when user input is immediately included in a server response without proper validation or output encoding.

**Testing Procedure:**
1. Open the XSS (Reflected) section in DVWA.
2. Enter a harmless test input.
3. Submit the input.
4. Observe the browser response.
5. Check whether the input is interpreted as executable JavaScript.
6. Capture the testing result.

**Observation:**

The test demonstrates how unsafe handling of request parameters can lead to script execution in a browser.

## 5. Screenshots

Store your practical screenshots in the `Screenshots/` directory.

Suggested screenshot names:

- `01-Stored-XSS-Normal-Input.png`
- `02-Stored-XSS-Result.png`
- `03-Reflected-XSS-Normal.png`
- `05-Reflected XSS.png`
- `06-Reflected-XSS-Result.png`

## 6. Prevention and Mitigation

The following security practices help prevent XSS vulnerabilities:

1. **Input Validation:** Validate user input before processing it.
2. **Output Encoding:** Encode untrusted data before displaying it in HTML.
3. **Content Security Policy (CSP):** Apply CSP headers to restrict the execution of unauthorized scripts.
4. **Secure Frameworks:** Use frameworks that automatically escape untrusted output.
5. **Avoid Unsafe JavaScript:** Avoid unsafe DOM operations such as assigning untrusted content to `innerHTML`.
6. **Cookie Protection:** Use HttpOnly and Secure cookie attributes where appropriate.

## 7. Results

Stored and Reflected XSS testing was conducted using DVWA in a controlled lab environment.

The practical helped demonstrate how improper input handling and output encoding can introduce XSS vulnerabilities in web applications.

## 8. Conclusion

This practical provided an understanding of Cross-Site Scripting vulnerabilities and their impact on web application security.

By testing Stored XSS and Reflected XSS, the importance of input validation, output encoding, and Content Security Policy was understood.

These security practices help developers build safer web applications and protect users from browser-based attacks.

---

**Project:** ApexPlanet Cybersecurity Internship  
**Task:** Task 3 – Web Application Security  
**Activity:** Cross-Site Scripting (XSS)  
**Tools Used:** Kali Linux, DVWA, Mozilla Firefox
