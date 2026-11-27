# Reconnaissance Report

## Project
Security Testing of a Simulated Web Application (DVWA)

## Target
- Application: Damn Vulnerable Web Application (DVWA)
- Environment: Kali Linux virtual machine
- Target URL: http://127.0.0.1:4280
- Target IP: 127.0.0.1
- Port: 4280
- Protocol: HTTP

## Objective
To identify the local web application, verify its availability, and collect basic service and HTTP information before security testing.

## Tools Used
- Kali Linux
- Nmap
- cURL
- Firefox

## Scope
Testing is restricted to the locally hosted DVWA application.

## Initial Observations
- The web service is accessible on port 4280.
- HTTP requests redirect to the login page.
- The web server identifies itself as Apache.
- PHP is used by the web application.

## Conclusion
Initial reconnaissance was completed by checking local service availability, identifying the web service, and collecting HTTP response headers.
