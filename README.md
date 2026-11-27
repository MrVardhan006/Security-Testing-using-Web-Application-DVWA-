# Security Testing of a Simulated Web Application (DVWA)

## Student Details
- Name: YAGANTI SREEVARDHAN REDDY
- Roll Number: 23102A010189
- Course: B.Tech Final Year CSE-AIML
- University: MOHAN BABU UNIVERSITY

## Project Overview
This project performs a basic vulnerability assessment of Damn Vulnerable Web Application (DVWA) in a controlled local lab environment. The purpose is to understand common web application vulnerabilities, perform safe tests, document observations, and recommend security improvements.

## Objectives
- Perform basic reconnaissance of the local web application.
- Identify web services and inspect HTTP responses.
- Study common web application vulnerabilities.
- Document testing observations and remediation recommendations.
- Practice ethical security testing in a controlled environment.

## Lab Environment
- Operating System: Kali Linux
- Virtualization: UTM
- Target Application: DVWA
- Target Address: http://127.0.0.1:4280
- Tools: Nmap, Browser, cURL

## Vulnerabilities Studied
1. SQL Injection (SQLi)
2. Reflected Cross-Site Scripting (XSS)
3. Stored Cross-Site Scripting (XSS)

## Project Structure
- `findings/` - Reconnaissance, HTTP analysis, and vulnerability findings.
- `scans/` - Saved service scan and HTTP header results.
- `report/` - Final vulnerability assessment report.
- `screenshots/` - Evidence screenshots (to be added).

## Scope and Ethics
All testing was performed against the locally hosted DVWA lab for educational purposes. No external websites or systems were targeted.

## Remediation Summary
- Use parameterized SQL queries and prepared statements.
- Apply context-aware output encoding to prevent XSS.
- Validate input on the server side.
- Safely handle and encode stored user content.

## Project Status
Educational vulnerability assessment and documentation in progress.
