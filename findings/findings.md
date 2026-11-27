# Vulnerability Assessment Findings

## 1. SQL Injection (SQLi)
- Category: Injection
- Target: DVWA SQL Injection module
- Status: Tested
- Risk: To be assessed
- Observation: The module was used to evaluate how the application handles database queries and user input.
- Recommendation: Use parameterized queries and input validation.

## 2. Reflected Cross-Site Scripting (XSS)
- Category: Client-side injection
- Target: DVWA Reflected XSS module
- Status: Tested
- Risk: To be assessed
- Observation: A browser alert was observed during testing.
- Recommendation: Context-aware output encoding and input validation.

## 3. Stored Cross-Site Scripting (XSS)
- Category: Client-side injection
- Target: DVWA Stored XSS module
- Status: Tested
- Risk: To be assessed
- Observation: Submitted guestbook content was displayed by the application; a popup was observed during the test.
- Recommendation: Encode stored content when displaying it and validate inputs.
