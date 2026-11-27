# Vulnerability Assessment and Penetration Testing Report

## 1. Executive Summary
This project presents a basic security assessment of a locally hosted Damn Vulnerable Web Application (DVWA). The assessment was conducted in a controlled lab environment using Kali Linux. The project focused on reconnaissance, service identification, HTTP analysis, and the study of common web application vulnerabilities.

## 2. Scope
The assessment was restricted to the DVWA application running locally.

- Target: DVWA
- URL: http://127.0.0.1:4280
- Environment: Kali Linux virtual machine running through UTM
- Scope: Local educational testing only

No external websites or systems were targeted.

## 3. Tools Used
- Kali Linux
- Nmap
- Web Browser
- cURL
- DVWA

## 4. Methodology
The assessment followed these basic phases:

1. Reconnaissance – Identified the target application and testing environment.
2. Service Identification – Used Nmap to inspect the service running on the target port.
3. HTTP Analysis – Examined HTTP response headers and cookie attributes.
4. Vulnerability Testing – Studied SQL Injection, Reflected XSS, and Stored XSS using DVWA modules.
5. Documentation – Recorded observations and remediation recommendations.

## 5. Reconnaissance and Service Scan
The target was hosted locally at 127.0.0.1 on port 4280.

The Nmap service scan identified:
- Port: 4280/tcp
- State: Open
- Service: HTTP
- Server: Apache HTTP Server 2.4.71 (Debian)

The web application was accessible and redirected to its login page.

## 6. HTTP Analysis
The HTTP response analysis recorded the following:

- HTTP Status: 302 Found
- Web Server: Apache 2.4.71 (Debian)
- PHP Version Header: 8.6.0 (as observed in the captured response)
- Redirect Location: login.php
- Cookie attributes observed included HttpOnly and SameSite=Strict.
- Cache-control directives were present in the captured response.

Recommendations:
- Minimize unnecessary server and technology version disclosure.
- Review cookie security settings.
- Use HTTPS in production environments.
- Apply secure session management and appropriate cache controls.

## 7. Vulnerability Assessment Findings

### 7.1 SQL Injection (SQLi)
- Category: Injection
- Target: DVWA SQL Injection module
- Status: Tested
- Risk: Not formally assessed
- Observation: The module was used to evaluate how the application handles user input in database queries.
- Recommendation:
  - Use parameterized queries and prepared statements.
  - Validate input on the server side.
  - Avoid constructing database queries by concatenating user input.

### 7.2 Reflected Cross-Site Scripting (XSS)
- Category: Client-side injection
- Target: DVWA Reflected XSS module
- Status: Tested
- Risk: Not formally assessed
- Observation: A browser alert was observed during testing.
- Recommendation:
  - Apply context-aware output encoding.
  - Validate user input.
  - Avoid inserting untrusted data into executable browser contexts.

### 7.3 Stored Cross-Site Scripting (XSS)
- Category: Client-side injection
- Target: DVWA Stored XSS module
- Status: Tested
- Risk: Not formally assessed
- Observation: Submitted guestbook content was displayed by the application; a browser alert was observed during testing.
- Recommendation:
  - Encode untrusted content when displaying it.
  - Validate input on the server side.
  - Apply appropriate sanitization where rich text is allowed.

## 8. General Remediation Recommendations
- Use secure coding practices.
- Implement server-side validation.
- Use parameterized database queries.
- Encode output according to its context.
- Secure cookies and session handling.
- Avoid unnecessary disclosure of server information.
- Perform regular security reviews and testing.

## 9. Limitations
- The assessment was performed against a deliberately vulnerable training application.
- Testing was limited to selected DVWA modules.
- The findings are educational observations, not a comprehensive security audit.
- Risk ratings have not been formally calculated.
- Results should not be generalized to production systems.

## 10. Conclusion
The project provided practical experience with basic reconnaissance, service identification, HTTP response analysis, and web application vulnerability testing in a controlled environment. The selected DVWA modules helped demonstrate common security weaknesses and the importance of secure input handling, output encoding, and database query protection.

## 11. Evidence
Supporting scan results and analysis are stored in the project folders:

- scans/service-scan.txt
- scans/http-headers.txt
- findings/recon.md
- findings/http-analysis.md
- findings/findings.md

Screenshots of the lab setup and practical testing will be added to the screenshots folder.

