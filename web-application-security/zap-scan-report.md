
# OWASP Juice Shop – ZAP Security Scan Report

## 1. Project Overview

- **Application:** OWASP Juice Shop
- **Testing Tool:** OWASP ZAP 2.17.1
- **Scan Type:** Automated Scan
- **Environment:** Localhost
- **Target URL:** http://localhost:3000
- **Scan Date:** 19 December 2026

## 2. Scan Summary

The automated scan identified three alert categories:

| Alert | Risk | Confidence |
|---|---|---|
| Content Security Policy (CSP) Header Not Set | Medium | High |
| Cross-Domain Misconfiguration | Medium | Medium |
| Modern Web Application | Informational | Medium |

## 3. Findings

### Finding 1: Content Security Policy (CSP) Header Not Set

- **Risk:** Medium
- **Confidence:** High
- **CWE:** 693
- **Description:** The application response did not include a Content Security Policy header.
- **Potential Impact:** Without an appropriate CSP, the browser has fewer restrictions on the sources from which scripts and other resources can load. This can increase exposure to certain attacks, including cross-site scripting.
- **Recommendation:** Configure a suitable Content-Security-Policy HTTP response header to restrict trusted sources.

### Finding 2: Cross-Domain Misconfiguration

- **Risk:** Medium
- **Confidence:** Medium
- **CWE:** 264
- **Evidence:** Access-Control-Allow-Origin: *
- **Description:** ZAP detected a permissive Cross-Origin Resource Sharing (CORS) configuration.
- **Potential Impact:** Depending on the endpoints and authentication controls, overly permissive cross-origin access may expose resources to untrusted websites.
- **Recommendation:** Restrict allowed origins to trusted domains and review CORS settings for sensitive endpoints.

### Finding 3: Modern Web Application

- **Risk:** Informational
- **Confidence:** Medium
- **Description:** ZAP identified characteristics of a modern web application.
- **Potential Impact:** This is an informational observation, not a confirmed vulnerability.
- **Recommendation:** Review the application's client-side functionality and ensure appropriate security controls are implemented.

## 4. Conclusion

The automated OWASP ZAP scan identified two medium-risk alert categories and one informational alert category.

The results highlight areas for further security review, particularly HTTP security headers and cross-origin resource sharing configuration.

These findings should be manually validated before being treated as confirmed exploitable vulnerabilities.

## 5. Tool Used

OWASP ZAP (Zed Attack Proxy) – Version 2.17.1
