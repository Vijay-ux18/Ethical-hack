# Task 4: OWASP Juice Shop Challenges

Solved **15 OWASP Juice Shop challenges** locally using Docker (`http://localhost:3000`) and mapped each vulnerability to the **OWASP Top 10 (2021)** with root cause analysis and secure coding fixes.

## Setup Steps
    sudo apt update && sudo apt install -y docker.io
    sudo systemctl start docker
    sudo docker run --rm -p 3000:3000 bkimminich/juice-shop

Open `http://localhost:3000` in Firefox.

## Solved Challenges & OWASP Top 10 Mapping

| # | Challenge | OWASP Top 10 (2021) | Payload / Action | Root Cause | Secure Fix |
|---|---|---|---|---|---|
| 1 | Score Board | A01: Broken Access Control | `/#/score-board` | Route hidden only in UI | Enforce server-side authorization checks |
| 2 | Admin Section | A01: Broken Access Control | `/#/administration` | Missing role verification | Require admin role JWT claim on API & routes |
| 3 | Confidential Document | A01: Broken Access Control | `/ftp/acquisitions.md` | Directory listing enabled | Disable autoindex; restrict sensitive file access |
| 4 | View Basket | A01: Broken Access Control | Modify `/rest/basket/{id}` | Insecure Direct Object Reference (IDOR) | Verify basket owner matches authenticated user |
| 5 | Exposure of Backup File | A02: Cryptographic Failures | `/ftp/coupons_2013.md.bak` | Sensitive backup left in web root | Remove `.bak` files from production servers |
| 6 | Login Admin | A03: Injection | `' OR 1=1--` | Unparameterized SQL query | Use prepared statements / ORM parameterization |
| 7 | Login Jim | A03: Injection | `jim@juice-sh.op'--` | Unparameterized SQL query | Use prepared statements / ORM parameterization |
| 8 | Login Bender | A03: Injection | `bender@juice-sh.op'--` | Unparameterized SQL query | Use prepared statements / ORM parameterization |
| 9 | DOM XSS | A03: Injection | `<iframe src="javascript:alert('xss')">` | Unsanitized DOM sink | Use DOMPurify & Content Security Policy (CSP) |
| 10 | Reflected XSS | A03: Injection | `?id=<iframe src="javascript:alert('xss')">` | Reflected untrusted query param | Context-aware output encoding |
| 11 | Zero Stars | A04: Insecure Design | Set `"rating":0` in Burp | Client-side only validation | Enforce `1 <= rating <= 5` server-side |
| 12 | Negative Order | A04: Insecure Design | Set `quantity: -10` in Burp | Missing business logic check | Validate `quantity > 0` server-side |
| 13 | Error Handling | A05: Security Misconfiguration | `/rest/products/search?q='` | Verbose stack traces enabled | Return generic error messages in production |
| 14 | Exposed Metrics | A05: Security Misconfiguration | `/metrics` | Monitoring endpoint public | Restrict `/metrics` to internal network/auth |
| 15 | Forged Feedback | A07/A08: Auth & Integrity | Modify `UserId` in POST body | Trusting client-supplied user ID | Derive `UserId` strictly from server session/JWT |

## Screenshots
- [01 - Score Board (15 Solved)](screenshots/01-score-board-solved.png)
- [02 - SQLi Admin Login](screenshots/02-sqli-admin-login.png)
- [03 - DOM XSS Alert](screenshots/03-dom-xss.png)
- [04 - FTP Sensitive Files](screenshots/04-ftp-sensitive-files.png)
- [05 - Exposed Metrics / Error Trace](screenshots/05-error-handling-metrics.png)
