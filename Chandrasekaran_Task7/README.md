# Task 7: Vulnerability Scanning with Nikto

**Name:** Chandrasekaran N
**Track:** Security Analyst | AICTE Oasis Infobyte Internship (OIBSIP)

## 1. Objective

To run Nikto, an automated web server scanner, against a web application I
control, analyse what it reports, and document each issue with its risk,
severity and recommended fix.

## 2. Environment

| Item | Details |
|---|---|
| Operating system | Kali Linux in VMware (NAT network) |
| Scanner | Nikto 2.6.0 |
| Target | DVWA running locally at `http://127.0.0.1:42001` |
| Web server | nginx 1.28.2 |
| DVWA security level | Low |

## 3. Installation and Setup

1. Downloaded the Kali Linux VMware image and opened it in VMware.
2. Confirmed Nikto, Nmap, Wireshark, sqlmap and Burp Suite work.
3. Installed DVWA with `sudo apt install dvwa` and started it with
   `sudo dvwa-start`.
4. Opened DVWA in Firefox, clicked Create / Reset Database and logged in.

## 4. Scans Performed

| Scan | Command | Result |
|---|---|---|
| Basic | `nikto -h http://127.0.0.1:42001` | 8,191 requests, 8 items reported |
| Saved output | `nikto -h http://127.0.0.1:42001 -o nikto_scan_results.txt -Format txt` | Results saved to file |
| Deep | `nikto -h http://127.0.0.1:42001 -C all -o nikto_scan_deep.txt -Format txt` | 9,018 requests, 8 items reported |
| SSL | `-ssl` not run | The target serves plain HTTP only, so there is no HTTPS service to check |

## 5. Findings

| # | Finding | Why it is a risk | How to fix | Severity |
|---|---|---|---|---|
| 1 | Missing `Content-Security-Policy` header | Nothing limits which scripts the browser may run, so XSS is easier to exploit | Add a CSP header in the nginx config | Medium |
| 2 | Missing `X-Content-Type-Options` header | The browser may guess file types (MIME sniffing) and run content unexpectedly | `add_header X-Content-Type-Options "nosniff" always;` | Low |
| 3 | Missing `Permissions-Policy` header | No restriction on browser features such as camera or location | Add a `Permissions-Policy` header | Low |
| 4 | Missing `Strict-Transport-Security` header | Nothing tells browsers to use HTTPS; relevant because the site runs on HTTP | Serve over HTTPS, then add HSTS | Low |
| 5 | Missing `Referrer-Policy` header | Full page URLs may leak to other sites | Add a `Referrer-Policy` header | Low |
| 6 | `/login.php` discovered | An admin login page is easy to find and can be targeted by brute force | Restrict access, add rate limiting | Informational |
| 7 | `X-Frame-Options` is deprecated | The modern replacement is the CSP `frame-ancestors` directive, which also prevents clickjacking | Use `frame-ancestors` in the CSP | Low |
| 8 | `README.md` publicly readable (found by me in the verbose log, returned HTTP 200, 30,501 bytes) | Reveals the application name and setup details that help an attacker | Remove the file from the web root or deny access to it | Low |
| 9 | Server version disclosed (`nginx/1.28.2`) | Lets an attacker look up known flaws for that exact version | `server_tokens off;` in nginx | Low |

Nikto reported `X-Content-Type-Options` twice, so I counted it once in this
table. All header findings fall under OWASP Top 10 A05: Security
Misconfiguration. Header and nginx syntax should be checked against the nginx
documentation (nginx.org) before use.

## 6. What Nikto Does and Why It Is "Noisy"

Nikto sends thousands of requests for known risky files, directories and
misconfigurations and reports what the server answers. In my scans it made
about 8,000 to 9,000 requests to find only 8 items. Almost every request was
a 404, because Nikto tests for software this server does not run (Lotus
Domino, WordPress, Axis and others). Each request is a log entry, so an
IDS or a SOC analyst would see the scan immediately. That is what "noisy"
means.

## 7. Nikto vs Nmap

Nmap maps a network: it finds hosts, open ports and the services running on
them. Nikto works one layer higher: it examines a web server on a known port
for misconfigurations, dangerous files and outdated components.

## 8. Limitations

- The scan was unauthenticated. DVWA redirects visitors to the login page, so
  most of the application sits behind a login Nikto never reached.
- DVWA's real flaws (SQL injection, XSS) are application logic problems that
  Nikto cannot detect. They need manual testing, which I do in Task 9.
- Nikto's update check failed with a 403 error, so the signature database was
  not refreshed.
- The `-ssl` scan was not applicable, because the target has no HTTPS.

## 9. Screenshots

![Basic Nikto scan](screenshots/01_nikto_basic_scan.png)
![Saved output](screenshots/02_nikto_saved_output.png)
![Exposed README.md](screenshots/03_readme_exposure.png)

## 10. Demo Video

(Paste your video link here.)

## 11. Ethics Note

I scanned only DVWA running on my own virtual machine. No external or
third-party system was scanned.

## 12. References

- Nikto project: https://github.com/sullo/nikto
- OWASP Top 10: https://owasp.org
- MDN Web Docs, HTTP security headers: https://developer.mozilla.org
- nginx documentation: https://nginx.org
