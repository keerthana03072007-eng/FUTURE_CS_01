# FUTURE_CS_01 - Vulnerability Assessment Report

## Future Interns Cyber Security Internship

### Task 1: Vulnerability Assessment

#### Target Website
http://zero.webappsecurity.com

## Objective
Perform a vulnerability assessment on a live web application using industry-standard security tools and identify security weaknesses.

## Tools Used
- Nmap
- SecurityHeaders.com
- Browser Developer Tools
- WPS Office

## Methodology
1. Performed port scanning using Nmap.
2. Analyzed HTTP security headers.
3. Inspected server response headers.
4. Identified vulnerabilities.
5. Classified risks based on severity.
6. Suggested remediation measures.

## Findings

### High Risk Vulnerabilities
- Missing Content Security Policy (CSP)
- Missing X-Frame-Options
- Website accessible over HTTP
- Lax CORS Policy
- Port 80 Open

### Medium Risk Vulnerabilities
- Missing X-Content-Type-Options
- Missing Referrer-Policy
- Missing Permissions-Policy
- Server Version Exposure
- Port 8080 Open

### Low Risk Vulnerabilities
- Port 443 Open (HTTPS)

## Risk Summary
| Risk Level | Count |
|------------|--------|
| High | 5 |
| Medium | 5 |
| Low | 1 |

## Recommendations
- Enforce HTTPS
- Implement Security Headers
- Restrict CORS Configuration
- Hide Server Version Information
- Close Unnecessary Open Ports
- Perform Regular Security Audits

## References
- https://nmap.org
- https://securityheaders.com
- https://owasp.org

## Author
Keerthana r
## Repository
FUTURE_CS_01# FUTURE_CS_01
