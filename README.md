# SWYNEX Security Fundamentals Assessment

**Intern:** Lalitha R | CEH Certified
**Task:** Task 1 — Security Fundamentals Assessment
**Environment:** DVWA (Damn Vulnerable Web Application) — intentionally vulnerable training lab, locally hosted
**Authorization:** Testing performed exclusively on a local, self-hosted lab environment. No external or production systems were accessed.

---

## Summary

A security assessment was performed on DVWA, an intentionally vulnerable web application used for security training. The objective was to identify common web application vulnerabilities, document their risk, provide evidence, and recommend mitigations.

**5 vulnerabilities identified**, ranging from Critical to Medium severity, all mapped to the OWASP Top 10.

---

## Findings

### 1. SQL Injection (Critical)

**Affected Component:** Login form — `username` parameter
**Risk:** An attacker can bypass authentication or extract the entire user database without valid credentials, since user input is passed directly into the SQL query without sanitisation.

**Evidence:**
```
Payload tested: ' OR 1=1-- -
Result: Application returned all user records instead of a single match,
confirming the input was not sanitised before being used in the SQL query.
```

**Recommended Mitigation:**
- Use parameterised queries / prepared statements instead of string concatenation
- Apply input validation and allowlisting
- Enforce least privilege on the database account used by the application

---

### 2. Stored Cross-Site Scripting — XSS (High)

**Affected Component:** Comment/guestbook submission field
**Risk:** Malicious JavaScript submitted by one user is stored and executed in the browser of every other user who views the page — allowing session hijacking or credential theft.

**Evidence:**
```
Payload tested: <script>alert(document.cookie)</script>
Result: The script executed automatically for any user who later viewed
the page, confirming the input was stored and rendered without encoding.
```

**Recommended Mitigation:**
- HTML-encode all user-generated output before rendering
- Implement a Content Security Policy (CSP) header
- Set the HttpOnly flag on session cookies to prevent JavaScript access

---

### 3. Cross-Site Request Forgery — CSRF (High)

**Affected Component:** Password change function
**Risk:** An authenticated user can be tricked into unknowingly changing their own password via a malicious link or embedded image, since the application does not verify that the request was intentional.

**Evidence:**
```
A crafted request to the password-change endpoint succeeded without
any confirmation step or anti-CSRF token, while using an active session.
```

**Recommended Mitigation:**
- Implement anti-CSRF tokens on all state-changing requests
- Set the SameSite=Strict attribute on session cookies
- Require re-authentication for sensitive account actions

---

### 4. Brute Force — No Rate Limiting (High)

**Affected Component:** Login endpoint
**Risk:** The application does not limit repeated login attempts, allowing an attacker to systematically guess passwords without any lockout or delay.

**Evidence:**
```
Multiple rapid login attempts with different passwords were all processed
without any delay, CAPTCHA, or account lockout after repeated failures.
```

**Recommended Mitigation:**
- Implement account lockout after a fixed number of failed attempts
- Add rate limiting per IP address
- Introduce CAPTCHA after repeated failed logins

---

### 5. Security Misconfiguration — Verbose Error Messages (Medium)

**Affected Component:** Application-wide error handling
**Risk:** Database and application errors are displayed directly to the user, revealing internal structure (table names, file paths) that helps an attacker plan further attacks.

**Evidence:**
```
Submitting an unexpected character in an input field returned a raw
database error message instead of a generic, user-safe error page.
```

**Recommended Mitigation:**
- Disable detailed error messages in production
- Log errors server-side only
- Display generic error messages to end users

---

## Risk Summary

| Finding | Severity | OWASP Category |
|---|---|---|
| SQL Injection | Critical | A03:2021 – Injection |
| Stored XSS | High | A03:2021 – Injection |
| CSRF | High | A01:2021 – Broken Access Control |
| Brute Force | High | A07:2021 – Auth Failures |
| Verbose Errors | Medium | A05:2021 – Security Misconfiguration |

---

## Methodology

1. **Reconnaissance** — identified input fields and application functionality
2. **Manual Testing** — tested each input field with common attack payloads
3. **Evidence Collection** — documented request, payload, and response for each finding
4. **Risk Assessment** — assigned severity based on exploitability and business impact
5. **Remediation Mapping** — recommended fixes aligned with OWASP best practices

---

*This assessment was conducted entirely within an authorised, self-hosted training lab environment (DVWA) for educational purposes as part of the SWYNEX Technologies internship program.*
