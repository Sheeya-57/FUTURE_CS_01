#Web Application Vulnerability Assessment – OWASP Juice Shop

##Project Overview
This project is part of a **Cybersecurity Internship task** focused on understanding and identifying common web application vulnerabilities.  
The assessment was performed on **OWASP Juice Shop**, an intentionally vulnerable web application designed for security learning and practice.

The project demonstrates practical knowledge of:
- Web application security testing
- OWASP Top 10 vulnerabilities
- Vulnerability documentation and reporting

---

##Objectives
- Learn basics of web application security testing
- Perform vulnerability scanning using OWASP ZAP
- Identify common vulnerabilities such as SQL Injection and XSS
- Map findings to OWASP Top 10
- Prepare a professional security assessment report

---

##Tools & Technologies Used
- **OWASP Juice Shop** – Vulnerable test web application
- **OWASP ZAP** – Web application security scanner
- **Firefox Browser** – Configured with ZAP proxy
- **Kali Linux** – Penetration testing OS (VirtualBox)
- **VirtualBox** – Virtualization platform
- **MS Word / Google Docs** – Report documentation

---

##Vulnerabilities Identified

###SQL Injection (High Severity)
- Authentication bypass using crafted SQL payload
- Payload example:' OR '1'='1

- OWASP Top 10 Mapping: **A03 – Injection**

##Cross-Site Scripting (XSS) (Medium Severity)

- User input accepted without proper sanitization
- Tested via search and review input fields
- Payload examples:
```html
<script>alert(1)</script>
<img src=x onerror=alert('XSS')>

OWASP Top 10 Mapping: A07 – Cross-Site Scripting
3. Security Misconfiguration
Missing security headers identified via passive scanning
OWASP Top 10 Mapping: A05 – Security Misconfiguration


##Project Structure

├── OWASP_Juice_Shop_Project_Report.docx
├── Screenshots/
│   ├── zap_dashboard.png
│   ├── sql_injection.png
│   ├── xss_test.png
│   └── alerts.png
├── README.md

##Report

A detailed Security Assessment Project Report is included, covering:
Introduction & objectives
Tools and methodology
Vulnerability analysis
OWASP Top 10 mapping
Conclusion & future scope
The report is available in Word format and can be exported to PDF for submission.


This project was conducted strictly for educational purposes on an intentionally vulnerable application (OWASP Juice Shop).
No real-world systems were harmed or targeted.

##Conclusion

This project provided hands-on experience in web application security testing and helped understand how common vulnerabilities can impact application security. Proper secure coding practices and regular security testing are essential to protect web applications from attacks.


##References

OWASP Top 10 Documentation
OWASP Juice Shop Official Documentation
OWASP ZAP User Guide