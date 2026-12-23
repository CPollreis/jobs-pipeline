# apply-pipeline

Caleb's internship pipeline: collect postings from the last N days, tailor a one-page resume per posting, fill each form, track everything. Built on [AutoInternshipClaude](https://github.com/pqthangv/AutoInternshipClaude) (MIT, see LICENSE; upstream commit in `UPSTREAM_COMMIT`), merged with Caleb's original `apply-jobs` skill (kept in `legacy/`).

## Pipeline

```mermaid
flowchart TD
    A["You: 'apply jobs N' (+ fill all / submit)"] --> B

    subgraph B["1. Collect: last N days only (apply-jobs)"]
        B1["GitHub lists<br/>SimplifyJobs, speedyapply SWE + AI, vanshb03<br/>(find_internships.py --days N)"]
        B2["intern-list.com<br/>(Chrome, 6 Airtable views, CA first)"]
    end

    B --> C["2. Tidy + dedupe<br/>tracker, same role, 2 per company, best-known first"]
    C --> D{"3. Check-in<br/>counts by source, pick A/B/C batch size,<br/>approve account creation?"}
    D --> E["4. Eligibility screen<br/>fetch_posting.py + site-notes.md<br/>(citizenship, clearance, ITAR, degree, TN)"]
    E --> F["5. Tailor: 1 subagent per posting<br/>one-page resume: content from master resume.tex,<br/>layout from resume_autonomous.tex,<br/>fact + ATS checks, cover letter only if required"]
    F --> G["6. Fill: 1 subagent per application<br/>AutoInternship extension, then Claude finishes"]
    G --> H{"Account page?"}
    H -- "approved" --> H1["Chrome suggested password<br/>else fill all but password (option B)"]
    H -- "not approved" --> H2["Hand over the tab"]
    H1 --> I
    H2 --> I
    G --> I["7. One hand-off message<br/>passwords, codes, CAPTCHAs, unanswered questions"]
    I --> J{"Mode"}
    J -- "Review / Fill all" --> K["You review + click Submit"]
    J -- "Submit" --> L["7-point check, Claude submits"]
    K --> M["8. Records<br/>tracker.xlsx, Applications/ folder,<br/>new pitfalls appended to site-notes.md"]
    L --> M
    M --> N["internship-tracker<br/>status updates, follow-ups, interview prep"]
```

## Layout

| Path | What |
|---|---|
| `skills/apply-jobs/` | Front door. "apply jobs 3" collects the last N days from every source, asks about accounts, then runs the batch. |
| `skills/internship-application/` | Engine (upstream, modified): eligibility screen, tailoring, filling, submit modes, records. |
| `skills/internship-tracker/` | Upstream: tracker.xlsx, status updates, interview prep, follow-ups. |
| `skills/internship-application/references/site-notes.md` | Caleb's site pitfalls. Agents append to it. |
| `extension/` | AutoInternship Chrome extension (upstream v1.1.13, security-reviewed 2026-12-05). |
| `workspace/` | Git-ignored job-search folder: `profile.json`, `jobs.txt`, `tracker.xlsx`, `Applications/`, `resume/resume.tex` (symlink to the master, read only). |
| `legacy/` | The old apply-jobs skill. |

The three skills are symlinked into `~/.claude/skills/`, so editing them here takes effect right away.

## Decisions (2026-12-05)

- Sources: SimplifyJobs, speedyapply SWE + AI, vanshb03 (script), plus intern-list.com (Chrome). Only postings from the last N days.
- Eligibility, tailoring, filling, submitting, records, follow-up: upstream.
- Cover letters and written answers: only when required.
- Accounts: agents create them only when Caleb approves for that batch (Chrome suggested password, else agents fill the whole account page except the password and hand it over as one step (option B)). Never invented passwords, existing-account sign-ins or verification codes.
- One subagent per posting (upstream batch.md).

## Decisions (2026-12-22)

- Jobright is out: no job feed, autofill, account creation or side panel. Forms are filled with the AutoInternship extension in `extension/`, then Claude finishes. An intern-list link that lands on a Jobright page is only read for the employer's link.
- Resumes are unchanged: one subagent per posting, content from the master `~/dev/resume/resume.tex`, tailored to the posting's keywords.

## Changes from upstream

Search for these when merging upstream updates: `references/filling.md` ("Sign-ins and accounts", cover letter bullets), `references/tailoring.md` ("Cover letter"), `references/batch.md` (sign-in tabs, `Accounts:` line, site-notes line, cover letter lines), `references/submitting.md` ("Still the user's"), `SKILL.md` ("Caleb's setup", cover letter, written answers), new `references/site-notes.md`.

## Setup

- Python: `.venv/` (openpyxl, pypdf). Recreate: `python3 -m venv .venv && .venv/bin/pip install openpyxl pypdf`.
- LaTeX: pdflatex (MacTeX).
- Extension: in Chrome open `chrome://extensions`, turn on Developer mode, click Load unpacked, choose `~/dev/apply-pipeline/extension`. Then on its profile page click Restore from backup and choose `workspace/profile.json`. Loading it unpacked (not from the Web Store) means it only changes when you change it.
- Claude in Chrome must be installed and signed in.

## Use

"apply jobs 3", "apply to jobs from the last week fill all", "what have I applied to?", "I submitted Northwind".
