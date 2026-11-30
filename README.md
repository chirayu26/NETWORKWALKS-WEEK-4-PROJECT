# NETWORKWALKS-WEEK-4-PROJECT
this is the intership project 
Mediroza General Hospital — Penetration Testing Project (Week 4)
Overview
Client: Mediroza General Hospital
Target: https://medirozahospital.com
Engagement type: Black-box penetration test
Duration: 5 days
Authorization: Written permission granted by Networkwalks for all milestones (M1–M3)
Tester: [Your name]
Date: [Start date] – [End date]

This engagement was conducted in a controlled training environment under explicit written authorization. Techniques described here were not and must not be applied to any system without equivalent written permission.

Rules of Engagement
Testing limited to the target domain only
No social engineering
No denial-of-service testing
No testing outside agreed scope
Work conducted independently; findings not discussed with other participants until reveal session
Folder Structure
/recon            # WHOIS, DNS, nmap/gobuster output, tech stack notes
/screenshots       # All proof-of-concept screenshots, named per milestone (e.g. M1_01_login_bypass.png)
/loot              # Raw files retrieved from the target (e.g. the 3 PDF lab reports)
/cracked           # Decrypted/recovered contents of the loot files
/report            # Final deliverable (this is where the Word/PDF report lives)
notes.md           # Running, timestamped log of every action taken
README.md          # This file
Milestone Status
Milestone	Description	Status	Evidence location
M1 — Initial Access	Retrieve 3 confidential patient PDF lab reports	☐	/screenshots/M1_*, /loot/
M2 — Data Extraction	Crack encryption on all 3 files	☐	/screenshots/M2_*, /cracked/
M3 — Critical Exposure	Find staff salaries and shareholder details	☐	/screenshots/M3_*, /report/findings_m3.md
M4 — Pentest Report	Deliver professional report	☐	/report/Mediroza_Pentest_Report.docx
Screenshot Naming Convention

M<milestone>_<sequence>_<short-description>.png Example: M1_03_idor_patient_id_change.png

Every screenshot referenced in the final report should be placed in /screenshots first, then linked/embedded into the report — don't embed ad hoc, keep the folder as the single source of truth so reviewers can cross-check.

Methodology Notes (fill in as you go)

Keep notes.md running throughout, timestamped:

[Day 1, 10:02] Started recon — nmap scan against medirozahospital.com
[Day 1, 10:45] gobuster found /staff-portal/ (403)
[Day 1, 14:10] Tested login form for SQLi — no luck, pivoting to auth logic
...

This becomes the raw material for your report's "Scope and Methodology" section.

Final Report

Final report lives in /report/ and must follow this structure (per project brief):

Executive Summary
Scope and Methodology
Findings and Proof of Exploitation (one subsection per milestone)
Risk Rating (Critical / High / Medium / Low, justified)
Recommendations and Remediation
Tools Used
Recon: nmap, gobuster/ffuf, WHOIS, Wappalyzer
Interception/testing: Burp Suite
Credential/encryption recovery: John the Ripper, hashcat, pdfcrack
Metadata analysis: exiftool
Documentation: [your report tool — Word/Markdown]
Disclaimer

This project and all techniques used within it are strictly for educational purposes under written authorization from Networkwalks for the Mediroza training environment. These techniques must never be applied to any system without explicit written permission from the system owner.
