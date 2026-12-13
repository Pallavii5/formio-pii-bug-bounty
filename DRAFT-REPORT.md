# Form.io — Unauthenticated PII Exposure in Tenant Form Submissions

### Full illustrated report (draft)

![Severity](https://img.shields.io/badge/Severity-High-red)
![CVSS](https://img.shields.io/badge/CVSS_3.1-7.5-orange)
![Scope](https://img.shields.io/badge/Scope-*.form.io-blue)
![Auth](https://img.shields.io/badge/Auth-None-brightgreen)
![Records](https://img.shields.io/badge/Records-5%2C706%2B-purple)

> **Status:** DRAFT for review · **Prepared:** 2026-12-13 · **Researchers:** [Pallavii5](https://github.com/Pallavii5), Palalvi
> **Program / asset:** Form.io bug bounty — wildcard `*.form.io`
> **Email sent:** `security@form.io` (CC `contact@hexasentra.com`) — acknowledged by Form.io Support

---

## Contents

1. [At a glance](#1-at-a-glance)
2. [Executive summary](#2-executive-summary)
3. [Severity and CVSS](#3-severity-and-cvss)
4. [Affected assets](#4-affected-assets)
5. [Visual proof — screenshots](#5-visual-proof--screenshots)
6. [Data inventory](#6-data-inventory)
7. [Root cause](#7-root-cause)
8. [Steps to reproduce](#8-steps-to-reproduce)
9. [Expected vs. actual](#9-expected-vs-actual)
10. [Impact](#10-impact)
11. [Evidence](#11-evidence)
12. [Remediation](#12-remediation)
13. [Mitigation](#13-mitigation)
14. [References](#14-references)
15. [Timeline](#15-timeline)

---

## 1. At a glance

| | |
|---|---|
| **Program** | Form.io |
| **Scope** | `*.form.io` (wildcard — all subdomains) |
| **Class** | Broken access control → sensitive data exposure (CWE-200, CWE-359) |
| **Severity** | **High** |
| **CVSS 3.1** | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` = **7.5** |
| **Authentication required** | **None** |
| **Confirmed records** | **5,706+** across 4 tenants |
| **Most sensitive** | 5,601 employee health-screening records |
| **Status** | Reported to `security@form.io`; awaiting triage |
| **Full PoC** | [`poc.sh`](poc.sh) · [`HACKERONE-REPORT.md`](HACKERONE-REPORT.md) |

---

## 2. Executive summary

Several tenant projects hosted under the `*.form.io` wildcard expose their form submissions to **unauthenticated** visitors. A plain `GET` to the submission API — no account, cookie, or token — returns complete submission records, including names, emails, phone numbers, employee IDs, work locations, health-screening answers, and business/financial data.

The root cause is the forms' **Submission Access → Read All** rule including the project's **Anonymous** role. Form.io enforces the rule exactly as configured; `/access` publishes the rule and the form paths publicly, so the exposure is easy to discover and harvest at scale.

Confirmed at the time of testing: **5,706+ records across four tenants**, led by **5,601 City of San Francisco staff health-screening records** and **91 cannabis grant applicants**.

---

## 3. Severity and CVSS

**CVSS 3.1: 7.5 (High)**

| Metric | Value | Why |
|---|---|---|
| Attack Vector | Network | Public HTTPS endpoints |
| Attack Complexity | Low | A single `curl`/browser request |
| Privileges Required | None | No account or token |
| User Interaction | None | Direct API access |
| Scope | Unchanged | Same security authority |
| Confidentiality | **High** | Full records incl. health and applicant data |
| Integrity | None | Read-only GETs |
| Availability | None | — |

Business impact is amplified by the data classes: employee health-clearance status and applicant contact/financial details.

---

## 4. Affected assets

| # | Host | Form | Records | Direct URL |
|---|---|---|---|---|
| 1 | `sfds.form.io` | `checkyourhealthforcitystaffv2` | **5,601** | https://sfds.form.io/checkyourhealthforcitystaffv2/submission?limit=1000 |
| 2 | `sfds.form.io` | `cannabisgrantapplication` | **91** | https://sfds.form.io/cannabisgrantapplication/submission?limit=100 |
| 3 | `sfds.form.io` | `vaccine-signups` | **2** | https://sfds.form.io/vaccine-signups/submission |
| 4 | `s9.form.io` | `s9demouserform` | 1 | https://s9.form.io/s9demouserform/submission |
| 5 | `s9.form.io` | `cpuserform` | 1 | https://s9.form.io/cpuserform/submission |
| 6 | `s9.form.io` | `hoereports` | 1 | https://s9.form.io/hoereports/submission |
| 7 | `s9.form.io` | `hoe/order` | 2 | https://s9.form.io/hoe/order/submission |
| 8 | `nufsmbsa.form.io` | `bsalabdatabase` | 4 | https://nufsmbsa.form.io/bsalabdatabase/submission |
| 9 | `carelogic.form.io` | `user` | 3 | https://carelogic.form.io/user/submission |

Public access documents: https://sfds.form.io/access · https://s9.form.io/access · https://nufsmbsa.form.io/access · https://carelogic.form.io/access

---

## 5. Visual proof — screenshots

All screenshots were captured on **2026-12-13** by loading the endpoint in a clean browser profile and reading the JSON response directly (no session). Each captures the first 10 records (or all, where fewer).

### 5.1 Raw API response (unauthenticated)

![Raw JSON response](screenshots/00-raw-json.png)

*The unmodified JSON returned to an anonymous client — `GET /checkyourhealthforcitystaffv2/submission?limit=3`.*

### 5.2 City staff health screening — 5,601 records

![SFDS health screening](screenshots/01-sfds-health.png)

*First 10 of 5,601 records. Fields: name, employee number, department, division, work location, `cleartowork` status.*
Direct: https://sfds.form.io/checkyourhealthforcitystaffv2/submission?limit=10

### 5.3 Cannabis grant applicants — 91 records

![SFDS cannabis applicants](screenshots/02-sfds-cannabis.png)

*First 10 of 91 applicant records: name, email, phone, business name, business address, tax number.*
Direct: https://sfds.form.io/cannabisgrantapplication/submission?limit=10

### 5.4 Vaccine signups — 2 records

![SFDS vaccine signups](screenshots/03-sfds-vaccine.png)

*Name, email, phone, job, ZIP, age, health-risk answer.*
Direct: https://sfds.form.io/vaccine-signups/submission

### 5.5 s9 — user records

![s9 users](screenshots/04-s9-users.png)

*Name, email, and role. The second form (`/cpuserform`) exposes another user.*
Direct: https://s9.form.io/s9demouserform/submission

### 5.6 s9 — customer orders

![s9 orders](screenshots/05-s9-orders.png)

*Customer name, address, city/state/ZIP, phone, order total.*
Direct: https://s9.form.io/hoe/order/submission

### 5.7 Northwestern lab PI database — 4 records

![NUFSMBSA lab database](screenshots/06-nufsmbsa-lab.png)

*PI name, PI email, department, room, research administrator.*
Direct: https://nufsmbsa.form.io/bsalabdatabase/submission

### 5.8 CareLogic — user emails

![CareLogic users](screenshots/07-carelogic-users.png)

*User email addresses.*
Direct: https://carelogic.form.io/user/submission

### 5.9 Why it is public — the access matrix

![SFDS access matrix](screenshots/08-sfds-access.png)

*The public `/access` document shows the anonymous role and the `read_all` rule that includes it.*
Direct: https://sfds.form.io/access

---

## 6. Data inventory

| Form | Records | Fields exposed |
|---|---:|---|
| `checkyourhealthforcitystaffv2` | 5,601 | `panel2Firstname`, `panel2PanelLastName`, `panel2DsWnumber` (employee ID), `panel2Department1`, `panel2Division1`, `panel7FieldsetAddressline1` (work location), `cleartowork`, `panel4HiddenNotOkToWork` |
| `cannabisgrantapplication` | 91 | applicant first/last name, email, phone, legal business name, DBA, business address, ownership %, tax number, licence types, rent/financial plans |
| `vaccine-signups` | 2 | name, email, phone, job, ZIP, age, COVID risk answers, insurance carrier, preferred language |
| `s9demouserform` / `cpuserform` | 1 + 1 | first name, last name, email, role |
| `hoereports` | 1 | salesperson name/email, Google Drive file IDs, Airtable base IDs |
| `hoe/order` | 2 | customer name, address, city, state, ZIP, phone, order total |
| `bsalabdatabase` | 4 | PI name, PI email, department, building/room, research administrators, chart strings, DCAM |
| `carelogic user` | 3 | email |

Total: **5,706 records**.

---

## 7. Root cause

Each affected form's `submissionAccess` has a `read_all` entry whose `roles` array contains the project's **Anonymous** role:

```json
{
  "type": "read_all",
  "roles": ["5e6febe6392a754cb3cf954d"]   // sfds.form.io anonymous role
}
```

Requests without a JWT are treated as anonymous and receive that role, so `GET /{form}/submission` returns every submission. The projects' `GET /access` documents are public and publish this rule, making the forms discoverable without guessing.

| Project | Anonymous role ID |
|---|---|
| `sfds.form.io` | `5e6febe6392a754cb3cf954d` |
| `s9.form.io` | `5a24458eb2958800016271d1` |
| `nufsmbsa.form.io` | `6070af9e8b7b915ae22012e1` |
| `carelogic.form.io` | `5cf7c4c6836bafb8d6b3717b` |

---

## 8. Steps to reproduce

1. **No login required.** Open https://sfds.form.io/access and note the anonymous role.
2. Open https://sfds.form.io/checkyourhealthforcitystaffv2/submission?limit=3 — HTTP `200`, three full records.
3. Page through the records:
   `?limit=1000&skip=0 … skip=5000` → `1000 + 1000 + 1000 + 1000 + 1000 + 601 = 5,601`.
4. Open https://sfds.form.io/cannabisgrantapplication/submission?limit=100 — 91 records.
5. Open https://sfds.form.io/vaccine-signups/submission — 2 records.
6. Open the s9, nufsmbsa, and carelogic endpoints in §4.
7. Open any single-record permalink (e.g. https://sfds.form.io/checkyourhealthforcitystaffv2/submission/608326073aaba79d425bebfe) — HTTP `200`.
8. Confirm no `x-jwt-token`, cookie, or `Authorization` header is sent at any step.

**One command:**

```bash
curl -s 'https://sfds.form.io/checkyourhealthforcitystaffv2/submission?limit=3' | jq .
```

---

## 9. Expected vs. actual

**Expected:** submissions on a data-collection form should require the configured role (e.g. Authenticated); anonymous requests should receive `401` or a reduced public projection.

**Actual:** anonymous `GET /{form}/submission` returns `200` with every submission and all fields, including employee numbers and health-clearance status.

---

## 10. Impact

- **Privacy:** 5,601 employees' names, employee numbers, departments, divisions, work locations, and health-clearance status.
- **Applicant data:** 91 cannabis grant applicants' names, emails, phones, business addresses, tax numbers, and financial plans.
- **Health data:** vaccine signups expose health-risk answers and insurance carriers.
- **Internal data:** lab PI emails, room numbers, and chart strings.
- **Scale:** no authentication or rate-limit gate; the data is scriptable in minutes and joinable with other datasets for phishing, spam, or identity correlation.
- **Compliance:** employee health information is sensitive under CCPA/CPRA (and GDPR where applicable).

---

## 11. Evidence

- **Repo:** https://github.com/Pallavii5/formio-pii-bug-bounty
- **Submission-ready report (HackerOne format):** [HACKERONE-REPORT.md](HACKERONE-REPORT.md)
- **Runnable PoC:** [poc.sh](poc.sh)
- **Raw JSON evidence:**
  - [`evidence/sfds-health-sample.json`](evidence/sfds-health-sample.json)
  - [`evidence/sfds-cannabis-sample.json`](evidence/sfds-cannabis-sample.json)
  - [`evidence/sfds-vaccine-sample.json`](evidence/sfds-vaccine-sample.json)
  - [`evidence/s9-user-sample.json`](evidence/s9-user-sample.json)
  - [`evidence/nufsmbsa-lab-sample.json`](evidence/nufsmbsa-lab-sample.json)
  - [`evidence/carelogic-user-sample.json`](evidence/carelogic-user-sample.json)

Sample record permalinks (all `200`, anonymous):

| Record | URL |
|---|---|
| SF health | https://sfds.form.io/checkyourhealthforcitystaffv2/submission/608326073aaba79d425bebfe |
| Cannabis | https://sfds.form.io/cannabisgrantapplication/submission/5f88b277658daf0eeab36c0f |
| Vaccine | https://sfds.form.io/vaccine-signups/submission/600b1169dc7abd2f078518bc |
| s9 user | https://s9.form.io/s9demouserform/submission/5dfd35bc6c404f2596e2ac9e |
| NU lab | https://nufsmbsa.form.io/bsalabdatabase/submission/61927913dce533363a5ca363 |
| CareLogic | https://carelogic.form.io/user/submission/5d08dd020952e421e0f41240 |

---

## 12. Remediation

1. **Per form (recommended):** Form.io builder → **Form → Access → Submissions → Read All** → replace *Anonymous* with *Authenticated* (or a specific role). Keep **Read Own** if users should see their own records.
2. **Via API:**

   ```bash
   curl -s -H "x-jwt-token: $TOKEN" "https://sfds.form.io/form/<FORM_ID>" -o form.json
   jq --arg auth "<AUTHENTICATED_ROLE_ID>" \
     '(.submissionAccess[] | select(.type=="read_all") | .roles) = [$auth]' \
     form.json > form.fixed.json
   curl -s -X PUT -H "x-jwt-token: $TOKEN" -H "Content-Type: application/json" \
     "https://sfds.form.io/form/<FORM_ID>" -d @form.fixed.json
   ```

3. **Verify:** the same anonymous URL should return `401`; `/access` should no longer list the anonymous role under `read_all`.

---

## 13. Mitigation (interim)

- Minimise fields on public forms (drop employee number/room/phone/financial fields).
- Split public lookup data from private records.
- Monitor unauthenticated `200`s on forms expected to be private.
- Audit the wildcard with the §8 step 1 query; the pattern appears on several projects.

---

## 14. References

- Form.io submission access and roles — https://help.form.io/userguide/forms/form-settings
- Form.io API documentation — https://apidocs.form.io/
- CWE-200 — Exposure of Sensitive Information to an Unauthorized Actor
- CWE-359 — Exposure of Private Personal Information to an Unauthorized Actor

---

## 15. Timeline

| Date | Event |
|---|---|
| 2026-12-12 | Issue discovered during wildcard recon (`*.form.io`) |
| 2026-12-13 | Counts and evidence confirmed; screenshots captured |
| 2026-12-13 | Report emailed to `security@form.io` (ack received from Form.io Support) |
| 2026-12-13 | Illustrated draft and submission report published |

---

*Researchers: Pallavii5, Palalvi · contact@hexasentra.com · read-only GET testing under the `*.form.io` wildcard.*
