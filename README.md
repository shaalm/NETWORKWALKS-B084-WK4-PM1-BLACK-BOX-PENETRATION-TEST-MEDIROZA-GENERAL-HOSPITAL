# Black-Box Penetration Test: Mediroza General Hospital
A guided black-box penetration test against the practice target `medirozahospital.com`, covering SQL injection authentication bypass, offline password cracking of downloaded PDF reports, and discovery of a critical data exposure via server metadata and an unprotected directory listing.

**Skill Tags:** `Kali` `SQLi` `Networkwalks` `John the Ripper` `HexStrike AI`

---

## 1. Report Details

| Field | Detail |
| :--- | :--- |
| **Pentester Name** | Chama Kasonde |
| **Program / Batch** | Networkwalks Cybersecurity Program, Batch B084 |
| **Target** | `medirozahospital.com` (practice/lab target) |
| **Test type** | Black-box penetration test |
| **Test date** | 27 November 2026 |
| **Milestones completed** | M1 (Authentication Bypass), M2 (Password Cracking & Data Review), M3 (Critical Data Exposure) |

## 2. Liability Disclaimer
This work is for education and research only, carried out on `medirozahospital.com`, a practice target provided by Networkwalks Academy specifically for this exercise. No real hospital, patient, or individual is involved. No system outside this authorized lab target was tested.

## 3. Executive Summary
This black-box penetration test against the Mediroza General Hospital Patient Portal identified three critical weaknesses:

1.  The patient login form was vulnerable to a classic SQL injection authentication bypass, allowing login without a valid password.
2.  Patient lab reports retrieved from the portal were protected with weak, easily guessable passwords, which were cracked offline using a combination of online tools and an AI-assisted John the Ripper workflow.
3.  Server enumeration revealed an unprotected directory listing exposing an old database backup file — containing the salaries of all hospital staff and confidential shareholder equity details.

Together, these findings show a complete compromise path: from a login form, to patient data, to full internal HR and ownership records.

## 4. Scope and Methodology
**In scope:** `https://medirozahospital.com` (Patient Portal, patient reports, and any publicly reachable directories on the same host).

**Methodology:** Black-box web application and server testing, following a standard four-phase approach:
*   Reconnaissance of the site's pages and configuration files (`robots.txt`).
*   Testing the login form for SQL injection.
*   Offline password cracking of files retrieved after gaining access.
*   Analysis of retrieved files and server directories to look for further exposed information.

## 5. Milestone 1 — Authentication Bypass (SQL Injection)

### 5.1 Reconnaissance
The site has a Patient Portal login. Initial reconnaissance included inspecting the `robots.txt` file via a `curl` request. This revealed three hidden directories that the site owner did not want indexed by search engines:
*   `/patient/`
*   `/staff/`
*   `/old/`

![Robots.txt Enumeration](1.Directory_indexing.png)

### 5.2 Testing for SQL Injection
Navigating to the Patient Portal (`/patient/login.php`), I tested the login form for SQL injection.

**Payload 1:** Username = `' OR '1'='1`, password left blank.

**Result:** A raw MySQL error was returned to the browser:
> `Warning: mysqli_query(): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''' OR '1'='1' at line 1`

![SQL Injection Error](2.Error_on_login_page.png)

This confirms the login form passes user input directly into a SQL query without sanitization — a classic SQL injection vulnerability.

**Payload 2 (Successful Bypass):** Username = `admin'-- -`, password left blank. The `--` comments out the rest of the original SQL query, so the password check is skipped entirely.

This logged straight into the "My lab reports" page without knowing any valid password.

![Patient Portal Accessed](3.Logged_in_with_lab_reports.png)

Three encrypted PDF lab reports were available for download: `patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`.

![Reports Download](5.Patient_docs_and_downloaded.png)

**Finding:** Authentication Bypass via SQL Injection — **Critical**.

## 6. Milestone 2 — Password Cracking and Data Review
All three downloaded PDFs were encrypted. A dual-approach methodology was utilized to crack them.

### 6.1 Online Cracking for PDFs 1 & 2 (Networkwalks Tools)
For the first two reports (`patient_report_1.pdf` and `patient_report_2.pdf`), an online approach was taken using the Networkwalks platform. 

**Hash Extraction:** The PDF files were uploaded to the Networkwalks Hash Calculator to extract the crackable `$pdf$` hash.

![Hash Calculator](7.Hash_Patient_report_1.png)

**Password Cracking:** The extracted hashes were loaded into the Networkwalks Password Cracker. A dictionary attack was launched.

![Password Cracker Interface](8.Passwordcracker_Patient_report_1.png)

The tool successfully processed the hash and cracked the weak password protecting the documents.

![Password Cracked Successfully](9.Password_Patient_report_1.png)

**Results:**
*   PDF 1 cracked `patient_report_1.pdf` → password `123456`
*   PDF 2 cracked `patient_report_2.pdf` → password `password`

### 6.2 Offline Cracking for PDF 3 (HexStrike AI & John the Ripper)
For the third report (`Report_3.pdf`), an AI-assisted local cracking approach was utilized via the HexStrike AI environment.

**Hash Calculation:** Using the HexStrike AI interface (Sonnet 5), the PDF file path was provided to calculate the initial hashes (MD5, SHA-1, SHA-256).
![HexStrike AI Hash Calculation](17.Hex_Paitent_Report_3.png)

**John the Ripper Execution:** The AI was then prompted to use the John the Ripper (JTR) tool within the HexStrike MCP server against the PDF file using the `rockyou.txt` wordlist.

During execution, the AI identified a parsing issue: the `P` (permissions) field in the extracted `$pdf$` hash needed to be a signed 32-bit integer, but the generator outputted it as an unsigned value (`4294967292` instead of `-4`). The AI corrected the hash format and successfully executed John the Ripper.

![HexStrike AI JtR Execution](18.Hex_Password_Paitent_Report_3.png)

**Result:** 
*   PDF 3 cracked `Report_3.pdf` → password `!@#$%^&`

### 6.3 PDF Content
The PDFs were opened using the cracked passwords. 

![PDF Password Prompt](19.Hex_Passwordinput_Paitent_Report_3.png)
![PDF Opened](20.Paitent_Report_3.png)

The files were confidential pathology lab reports containing patient full names, patient IDs, dates of birth, referring doctors, and lab test results (e.g., Emily Thompson's report).

**Finding:** Weak PDF Encryption Passwords — **High**.

## 7. Milestone 3 — Critical Data Exposure

### 7.1 Following the Clue
During the initial reconnaissance phase (Milestone 1), the `robots.txt` file exposed the `/old/` directory. Browsing to `https://medirozahospital.com/old/` revealed an unprotected directory listing (instead of a 403 Forbidden), exposing a database backup file.

![Directory Listing /old/](4.Old_files.png)

`mediroza_db_backup_2019.sql` | `2026-09-04 02:02` | `7k`
![mediroza_db_backup_2019.sql](21.Medirooza_db_backup_2019.png)

### 7.2 Confidential Data Inside the Backup
The SQL backup contained sensitive tables, including:
*   **Staff table:** Full names, job titles, departments, and monthly salaries for all hospital employees.
*   **Shareholders table:** Names, ownership percentages, and number of shares held for hospital shareholders.

**Finding:** Critical Data Exposure via Exposed Backup File — **Critical**.

## 8. Risk Rating Summary

| # | Finding | Risk Rating | Justification |
| :--- | :--- | :--- | :--- |
| 1 | **SQL Injection — Authentication Bypass** | 🔴 Critical | Allows full account takeover of any patient account without any valid credentials; direct, unauthenticated access to confidential medical data. |
| 2 | **Weak PDF Encryption Passwords** | 🟠 High | Confidential pathology reports protected only by common/weak passwords, cracked offline in seconds with basic dictionaries. |
| 3 | **Exposed /old/ Directory with DB Backup** | 🔴 Critical | A single unprotected URL exposes the full HR database — salaries, national IDs, and shareholder equity of the entire company. |

## 9. Recommendations and Remediation
1.  **Fix SQL Injection:** Rewrite all database queries using parameterized queries / prepared statements (e.g., PDO or `mysqli` prepared statements) instead of concatenating user input directly into SQL. Never display raw database errors to users in production.
2.  **Enforce strong file passwords:** Require long, randomly generated passwords for any password-protected PDF sent to patients, and deliver them through a separate secure channel.
3.  **Remove/secure the `/old/` directory:** Delete legacy backup files from the public web root entirely, or move them outside the webroot. Disable directory listing on the web server (e.g., `Options -Indexes`).
4.  **Audit all public directories** for other leftover/legacy files that may expose sensitive data.
5.  **Rotate any credentials** that may have been exposed in the backup and review access logs for the affected period.

## 10. Key Learnings
*   How an unsanitized login form can be bypassed entirely with a simple SQL injection payload (`admin'-- -`).
*   How to utilize a mix of online tools (Networkwalks) and offline tools (John the Ripper) to bypass document encryption.
*   **How AI (Claude via HexStrike) can be leveraged during a pentest to troubleshoot hash formatting errors (e.g., signed vs. unsigned 32-bit integers) and automate the execution of cracking tools.**
*   Why reviewing server configuration files like `robots.txt` is critical during reconnaissance, as they often point to hidden, sensitive directories.
*   That a full compromise chain (login bypass → weak file passwords → exposed backup) is often built from several individually small issues.

---
**Next Steps:**
*   Continue with the next weekly projects of the Networkwalks Cybersecurity Program.
*   Practice identifying SQL injection and directory listing issues on other practice targets.

*Part of the Networkwalks Cybersecurity internship Program, Batch B084.*

---

👤 **Author**
**Chama Kasonde**
Cybersecurity intern B084

LinkedIn: https://www.linkedin.com/in/chama-kasonde-548bab155/
