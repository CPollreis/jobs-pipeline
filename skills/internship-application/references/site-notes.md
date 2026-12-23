# Site notes (Caleb's runs, 2026-11 to 2026-12)

Read with filling.md. These came from real batches, filled with Jobright's autofill until 2026-12-22; the pipeline now fills only with the AutoInternship extension; add new ones at the end with the date.

## Eligibility patterns for a Canadian undergrad
- Skip: US-citizen-only, security clearance, export-control "US person" / ITAR (BAE, Apex, CFS, Centrus), PhD-only, Master's-only, "must already be authorized to work in the US / no sponsorship including TN".
- BAE always routes to BrassRing login. Motorola/Lenovo, ADP, SuccessFactors (Sign In only) and Salesforce fRecruit portals are login-gated.
- Rivian/VW requires US university enrollment and limits 5 applications per 90 days.
- Toyota Research Institute, MERL, Huawei, Multiverse, Wayve and Ciena AI/ML research interns are mostly Master's or PhD only. L3Harris Canada needs Secret clearance.
- ByteDance/TikTok caps applications at 2 per cycle.
- Ashby forms can hide US-person or export questions inside the form only (Shield AI): re-check on the form.
- "H1B Sponsor Likely" is a Jobright label, not a posting requirement.
- Qualcomm Markham AI/ML: already applied previously.

## Jobright (not used since 2026-12-22)
- Never use its job feed, autofill, account creation or side panel. If its panel shows on a page, ignore it.
- An intern-list link can open a `jobright.ai/jobs/info/<id>` page: read the employer link there ("Original Job Post") and leave.
- If its autofill ran anyway, it attached its own stored resume: attach the tailored PDF again, confirm the file name, and check every field against profile.json.

## Login walls
- Usually gated: Workday (Ciena, ADI, ABB, Hitachi, Victaulic), iCIMS (Garmin, ICE, ENFRA; can render blank to the extension), UKG/UltiPro (recruiting*.ultipro.*), Avature (Synopsys), BrassRing, SuccessFactors (PACCAR), Oracle HCM and Taleo (privacy terms first; Oracle's email step always ends in an email code), ADP Workforce Now (verification code after page 1).
- Dayforce has "Apply without Account" behind a privacy-statement checkbox.

## Per-site form quirks
- Greenhouse: education start date left blank (use Sept 2022); Country/City typeaheads often left blank. Company sites that embed Greenhouse (Zipline, SambaNova, Lyft) use a cross-origin frame: open the embed's own address (filling.md).
- Tesla careers: no login; step 2 "internship start date" must be filled or it blocks. Attach the resume on step 1 before continuing.
- SmartRecruiters oneclick-ui: file input in shadow DOM (use the extension's "Resume file (AutoInternship)" box); multi-page; City often blank.
- Rippling and Ashby: file_upload replaces the resume without removing the old one first.
- Workday skills step can add junk: use Skip.
- Siemens Healthineers: decline cookies before Apply works.
- Clicking "Remove file" can be blocked by the auto-mode classifier: upload over it instead.

## Browser
- All parallel subagents share one Chrome tab group, which can vanish. Record each employer URL in application-record.md so a form can resume in a new group.
- The extension sometimes returns "permission denied" on a domain (clearcompany, paylocity, sapsf, greenhouse, stripe): Caleb may need to allow the site in Claude in Chrome.
- browser_batch across different domains fails with permission denied: one domain per batch, and screenshot a new domain in its own call.
- CAPTCHAs (e.g. Susquehanna hCaptcha) and email codes always go to Caleb.
