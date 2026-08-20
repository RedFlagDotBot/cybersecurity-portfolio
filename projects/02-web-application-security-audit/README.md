# 02 — Web Application Security Audit

## Objective

Conduct a public-safe web application security audit on an intentionally vulnerable application or training platform, focusing on OWASP Top 10, evidence collection and remediation.

## Authorized Targets

Use only one of the following:

- OWASP Juice Shop local instance
- DVWA local instance
- PortSwigger Web Security Academy lab
- Another intentionally vulnerable local application

## Tools

- Burp Suite Community
- Browser DevTools
- curl
- Optional: OWASP ZAP

## Methodology

1. Map the application.
2. Identify authentication and session mechanisms.
3. Test input handling.
4. Validate findings manually.
5. Document impact and remediation.

## Application Mapping

[SCREENSHOT_REQUIRED: Target application homepage or lab page. Do not include personal account details.]

[TEXT_REQUIRED: List observed features: login, search, profile, upload, admin panel, API endpoints, etc.]

## Burp Suite Setup

[SCREENSHOT_REQUIRED: Burp Proxy HTTP history showing captured requests.]

Explain how Burp was used to intercept and analyze requests.

## Finding 1 — Example Web Vulnerability

[SCREENSHOT_REQUIRED: Burp Repeater showing the vulnerable request and modified parameter.]

[OUTPUT_REQUIRED: Describe the request, parameter, payload and application behavior.]

### Impact

[TEXT_REQUIRED: Explain what an attacker could do and why it matters.]

### Recommendation

[TEXT_REQUIRED: Provide practical remediation: input validation, output encoding, access control checks, secure session handling, parameterized queries, etc.]

## Finding 2 — Access Control or Session Issue

[SCREENSHOT_REQUIRED: Evidence showing authorization/session issue in a lab context.]

## Source Code Linkage

[OPTIONAL: If the lab includes source code, add a short section explaining whether the vulnerability can be confirmed in code.]

## Lessons Learned

[TEXT_REQUIRED: Explain what was learned about HTTP, session handling, input validation, Burp workflow and reporting.]
