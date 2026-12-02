# Fred Blog: Security Assessment

Security assessment of my own full-stack blog app (React + Node/Express + PostgreSQL), using OWASP ZAP 2.17.0 and manual code review, with fixes and re-scans.

- Target: fred-blog.vercel.app (own application, self-authorised)
- Application code: https://github.com/Fredrickighile/Blog_App
- Full write-up: [Fred-Blog-Security-Audit-Report.pdf](Fred-Blog-Security-Audit-Report.pdf)

## Results

| Scan | Alerts | Notes |
|---|---|---|
| Baseline | 10 | 0 High, 4 Medium, 3 Low, 3 Info |
| Scan 2 | 11 | New: server version leak (X-Powered-By) |
| Scan 3 | 10 | Headers not landing: vercel.json was in the wrong folder |
| Scan 4 | 14 | Headers live; ZAP now grades the CSP itself |
| Scan 5 | 5 | 0 High, 3 Medium, 0 Low, 2 Info |

Fixes made after scan 5 (Quill CVE-2021-3163 removed, CORP header on /assets) are **not yet re-scanned**.

## What was fixed

- Security headers: CSP, X-Frame-Options, HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, CORP/COOP
- Quill 1.3.7 (CVE-2021-3163) replaced with @uiw/react-md-editor
- Hardcoded JWT secret moved to an environment variable, 24h expiry added
- Removed exposed debug endpoints, locked down the upload endpoint
- JWT no longer stored in localStorage (httpOnly cookie only)
- Sanitiser added before rendering post HTML

## Known gaps

- CSP still has `style-src 'unsafe-inline'`
- Regex sanitiser should be replaced with DOMPurify
- No rate limiting on login yet
- Scan was unauthenticated, so logged-in endpoints were not tested by ZAP

## Layout

```
README.md
Fred-Blog-Security-Audit-Report.pdf
screenshots/   01 to 13, in scan order
```
