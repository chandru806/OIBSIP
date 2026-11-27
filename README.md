# OIBSIP
Oasis Infobyte Internship - Security Analyst Track

# Task 7: Vulnerability Scanning with Nikto

**Name:** Chandrasekaran
**Track:** Security Analyst | AICTE Oasis Infobyte Internship

## 1. Objective
(Describe what this task asks you to do, in one or two sentences.)

## 2. Environment
- OS: Kali Linux (VMware)
- Tool: Nikto 2.6.0
- Target: DVWA running locally at http://127.0.0.1:42001 (security level: Low)

## 3. Installation and Setup
(Steps you followed: Kali setup, installing DVWA, starting it, checking Nikto.)

## 4. Scans Performed
| Scan | Command | Purpose |
|---|---|---|
| Basic | `nikto -h http://127.0.0.1:42001` | ... |
| Saved output | `nikto -h http://127.0.0.1:42001 -o nikto_scan_results.txt -Format txt` | ... |
| Deep | `nikto -h http://127.0.0.1:42001 -C all -o nikto_scan_deep.txt -Format txt` | ... |
| SSL scan | Not applicable | (Explain why.) |

## 5. Findings
| # | Finding | Why it is a risk | How to fix | Severity |
|---|---|---|---|---|
| 1 | | | | |

## 6. What Nikto Does, and Why It Is "Noisy"
(Use your scan numbers: requests made versus items reported.)

## 7. Nikto vs Nmap
(Explain the difference in your own words.)

## 8. Limitations
(Unauthenticated scan, update check failed with 403, DVWA's real flaws not detected.)

## 9. Screenshots
![Basic scan](screenshots/01_nikto_basic_scan.png)
![Saved output](screenshots/02_nikto_saved_output.png)
![README exposure](screenshots/03_readme_exposure.png)

## 10. Demo Video
(Paste your video link here.)

## 11. Ethics Note
(State that you scanned only your own local VM.)

## 12. References
- Nikto GitHub repository
- OWASP Top 10
- MDN Web Docs (security headers)
