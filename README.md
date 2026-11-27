# Mediroza General Hospital — Penetration Testing Assessment

**Programme:** Networkwalks Cybersecurity Internship — Week 4  
**Batch:** B084  
**Assessment type:** Black-box web application penetration test  
**Target:** `https://medirozahospital.com`  
**Prepared by:** Jannatul Ferdous Sumu  
**Report date:** 27 November 2026

## 1. Project Overview

This repository documents my Week 4 penetration-testing assessment of the Mediroza General Hospital training target. I organized the work into three milestones:

- **M1 — Reconnaissance and web review:** I collected domain-registration and DNS information, reviewed HTTP response headers and website technologies, and examined `robots.txt`, the sitemap, and selected endpoint status codes.
- **M2 — PDF password recovery:** I extracted hashes from three instructor-provided encrypted PDF training files and tested them with Hashcat using the RockYou wordlist. I confirmed that all three PDFs opened after password recovery.
- **M3 — Staff salary and shareholder data review:** I reviewed SQL content supplied for the training exercise and summarized the requested staff salary and shareholder information.

> **Authorization and data handling:** The course brief states that written authorization was obtained for the controlled exercise. Use this material only within the instructor-authorized scope. Do not use this repository to access, download, or disclose real patient, employee, or shareholder information. Keep evidence redacted and confirm the provenance of supplied SQL data with the instructor.

## 2. Repository Structure

The working directory used during the assessment was organized as follows:

```text
Mediroza-Project/
└── M1/
    ├── Recon/
    │   ├── whois.txt
    │   ├── dns-a.txt
    │   ├── dns-mx.txt
    │   ├── dns-ns.txt
    │   ├── nslookup.txt
    │   ├── http-headers.txt
    │   ├── security-headers.txt
    │   ├── whatweb.txt
    │   └── robots.txt
    ├── Enumeration/
    │   ├── endpoint-status.txt
    │   └── M3-robots-evidence.txt
    └── Evidence/
        └── [screenshots and supporting evidence]
```

The filenames above describe the evidence items referenced in the report. Include only files that were actually collected and retained.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux terminal | Command-line environment for the assessment |
| WHOIS | Domain registration and nameserver information |
| `nslookup` | DNS A, MX, and NS lookups |
| `cURL` | HTTP response headers and endpoint status checks |
| WhatWeb | Website technology identification |
| Browser | Manual review of public website content |
| `pdf2john` | Extraction of hashes from the supplied encrypted PDF files |
| Hashcat v7.1.2 | Dictionary testing of PDF password hashes |
| RockYou wordlist | Password candidates used during the authorized training exercise |

## 4. M1 — Reconnaissance and Web Review

### Domain and DNS information

I identified the following details during reconnaissance:

- **Domain:** `medirozahospital.com`
- **Registrar:** NameCheap, Inc.
- **Creation date:** 14 August 2026
- **Expiry date:** 14 August 2027
- **Nameservers:** `dns1.namecheaphosting.com`, `dns2.namecheaphosting.com`
- **DNSSEC:** Unsigned
- **Domain status:** `clientTransferProhibited`
- **Resolved IPv4 address:** `199.188.201.16`
- **DNS resolver used in the displayed lookup:** `10.0.0.1`

The DNS lookup returned a non-authoritative answer. The recorded MX hosts were:

| Mail exchanger | Priority |
|---|---:|
| `mx1-hosting.jellyfish.systems` | 5 |
| `mx2-hosting.jellyfish.systems` | 10 |
| `mx3-hosting.jellyfish.systems` | 20 |

### HTTP and website review

I observed an HTTP 200 response from the cURL header request and a LiteSpeed server header. In the captured response, the selected security headers I checked were not present. One WhatWeb attempt returned 403 while cURL returned 200, so I recorded the differing results rather than assuming a single consistent response.

The `robots.txt` file listed these crawler-disallowed paths:

- `/patient/`
- `/staff/`
- `/old/`

The sitemap listed:

- `/index.html`
- `/about.html`
- `/doctors.html`
- `/contact.html`

My recorded endpoint checks returned HTTP 200 for the root page and the paths listed in the report, including `/patient/`, `/staff/`, and `/old/`.

**Important interpretation:** A path listed in `robots.txt` or returning HTTP 200 does not by itself prove that a directory listing, confidential file, or unauthenticated resource is accessible.

## 5. M2 — PDF Password Recovery

I tested three instructor-provided encrypted PDF training files. I extracted their hashes with `pdf2john` and used Hashcat mode `10500` with `/usr/share/wordlists/rockyou.txt`.

| PDF file | Hashcat mode | Result | Validation |
|---|---:|---|---|
| `patient_report_1.pdf` | 10500 | Cracked | Opened successfully |
| `patient_report_2.pdf` | 10500 | Cracked | Opened successfully |
| `patient_report_3.pdf` | 10500 | Cracked | Opened successfully |

I have not included the recovered passwords in this README. The report records the results and recommends stronger, unique passwords and secure document-sharing controls.

### Example commands

```bash
# Inspect a supplied PDF
pdfinfo filename.pdf

# Extract a PDF hash
pdf2john patient_report_1.pdf > pdf1.txt

# Run the authorized dictionary test
hashcat -m 10500 -a 0 ~/Downloads/pdf1.txt /usr/share/wordlists/rockyou.txt

# Display the recovered result locally
hashcat -m 10500 ~/Downloads/pdf1.txt --show
```

Repeat the hash extraction and testing with the corresponding filenames for the other instructor-provided PDFs.

## 6. M3 — Staff Salary and Shareholder Data Review

For M3, I reviewed SQL content supplied for the training exercise. I did not document a live database extraction command in the retained evidence.

### Staff salary summary

- **Staff records reviewed:** 30
- **Total monthly payroll:** R 2,027,000
- **Average monthly salary:** R 67,566.67

### Shareholder summary

- **Shareholder records reviewed:** 10
- **Total ownership represented:** 100%
- **Total shares represented:** 1,000,000
- **Ordinary share entries:** 8
- **Preferential share entries:** 2

I omitted national identification numbers, phone numbers, and employee email addresses from the report because they were not necessary for the stated objectives.

**Evidence limitation:** These figures were calculated from SQL content supplied for the exercise. The retained evidence does not independently prove that the same records were publicly retrievable from the target website, nor does it establish the provenance or authenticity of the supplied data.

## 7. Main Findings

| Finding | Observation | Status |
|---|---|---|
| Weak PDF password protection | I recovered all three passwords for the supplied training PDFs and confirmed that the files opened. | High — demonstrated on the training files |
| Sensitive-looking data in supplied SQL content | I reviewed staff and shareholder records supplied for analysis. Public unauthenticated access was not independently verified. | High if genuine data is exposed; potentially Critical if public exposure is verified |
| Legacy path in `robots.txt` | I observed `/old/` in `robots.txt` and an HTTP 200 response for that path. | Informational on current evidence |
| Selected security headers not observed | The selected headers were not present in the captured response. | Hardening opportunity; severity requires context |

## 8. Recommendations

I recommend that the system owner:

1. Verify, through the authorized assessment process, whether any backup file is accessible without authentication.
2. Keep database backups outside the public web document root.
3. Apply server-side authorization and least-privilege access controls.
4. Encrypt backups and store encryption keys separately.
5. Disable directory listing where it is not required.
6. Block direct web access to SQL dumps, archives, logs, and backup files.
7. Replace weak PDF passwords with long, unique passwords and secure sharing controls.
8. Remove obsolete directories and periodically review the web root for backup artefacts.
9. Review applicable HTTP security headers and validate the configuration with repeatable requests.
10. Retest after remediation and retain redacted evidence.

## 9. Evidence Checklist

Attach or retain the following evidence where it was actually collected:

- [ ] WHOIS output
- [ ] DNS A, MX, and NS lookup output
- [ ] HTTP response headers
- [ ] WhatWeb output
- [ ] `robots.txt` contents
- [ ] Endpoint status-code output
- [ ] Redacted `pdf2john` output for all three training PDFs
- [ ] Hashcat output showing `Status: Cracked` for all three PDFs (passwords redacted)
- [ ] Screenshots confirming the three PDFs opened
- [ ] Instructor-approved, redacted SQL excerpts or row-count evidence
- [ ] Evidence of directory listing or unauthenticated backup access, only if actually captured and approved

## 10. Limitations

This README summarizes the revised assessment report and the evidence described there. Some raw screenshots, complete HTTP responses, and proof of the exact PDF or SQL backup access path were not available when the report was prepared. I distinguish direct observations from instructor-supplied content and do not claim that public SQL backup exposure was confirmed.

---

**Reference document:** `Mediroza_Penetration_Testing_Report_Standardized.docx`
