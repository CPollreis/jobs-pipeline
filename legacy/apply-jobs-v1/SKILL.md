---
name: apply-jobs
description: Bulk-prep job applications for Caleb from the SimplifyJobs GitHub internship board, Jobright, and intern-list.com, limited to postings from the last N days. Use when Caleb says "apply to jobs from the last X days", "apply jobs 3", "run applications for the past week", or dictates anything like "apply for the last five days". Autofills in Chrome, never submits.
argument-hint: "<number of days, spoken or typed, e.g. 'last five days' or 3>"
---

# Apply to recent jobs (last N days)

Caleb triggers this by voice dictation, so the argument is free text. Full playbook and pitfalls: memory file `jobright-autofill-workflow.md`. Read it first; this skill is the runbook on top of it.

## 0. Browser: Claude in Chrome only

All browser work uses Claude in Chrome (`mcp__claude-in-chrome__*` tools), never the built-in browser or computer use. Load them in ONE ToolSearch call: `select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__find,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__file_upload,mcp__claude-in-chrome__form_input`. Agent prompts must say the same.

Start Chrome before the first browser call (Caleb's Chrome is usually closed):
```
open -a "Google Chrome"
```
Then call `tabs_context_mcp` with `createIfEmpty: true`. If it says the extension is not connected, wait ~5s (Monitor/until-loop, not sleep) and retry, up to 4 tries. Still failing: tell Caleb to check the extension is on and signed in to the same claude.ai account, and stop.

## 1. Get N (days)

Parse `$ARGUMENTS` for a day count:
- Digits ("3", "last 3 days") or number words ("three", "a couple" = 2, "a few" = 3).
- Units: "today"/"24 hours" = 1, "a week" = 7, "two weeks" = 14, "a month" = 30, "72 hours" = 3 (hours / 24, round up).
- Dictation noise is normal ("for", "four", "to", "two" mixups). If the only number word is "for"/"to" with no other count, ask.
- No number found: ask once, "How many days back?" and wait. Do not guess.

Echo back: "Pulling jobs posted in the last N days." then continue.

## 2. Collect jobs

**GitHub (SimplifyJobs):**
```
curl -s https://raw.githubusercontent.com/SimplifyJobs/Summer2027-Internships/dev/README.md
```
Parse the HTML `<tr>` rows. Age column is like `2d` / `0d` / `1mo`; keep rows with age <= N days. `↳` means same company as the row above. Skip rows marked closed (🔒). If the repo/season name 404s, check the SimplifyJobs org for the current season repo.

**Jobright:** open jobright.ai/jobs/recommend in Chrome, set the date-posted filter to the smallest window that covers N (24h / 3 days / week / month), then collect `jobs/info/<id>` URLs with JS while scrolling (the list is virtualized). If the filter window is wider than N, drop jobs whose posted time is older than N days.

**intern-list.com (updated daily):** each category on intern-list.com is an embedded Airtable shared view. Open these views directly in a Chrome tab (Canada first, since Caleb is Canadian):
- CA Engineering and Development: `https://airtable.com/embed/app742LMLO7tQP9dO/shrayOx4h0UMsWgfs`
- CA Software Engineering: `https://airtable.com/embed/app742LMLO7tQP9dO/shrnuGuK0LFqso8vt`
- CA Machine Learning and AI: `https://airtable.com/embed/app742LMLO7tQP9dO/shrUtHuyzXodJCjTv`
- US Engineering and Development: `https://airtable.com/embed/appmXHK6JoqQcSKf6/shruwVkAKPjHFdVJu`
- US Software Engineering: `https://airtable.com/embed/app17F0kkWQZhC6HB/shrOTtndhc6HSgnYb`
- US Machine Learning and AI: `https://airtable.com/embed/appjSXAWiVF4d1HoZ/shrf04yGbrK3IebAl`

If a link stops working, reload intern-list.com and read the fresh `airtable-link` attributes from its category headings (the IDs change over time). The grid is virtualized: sort by the date column newest first, then collect rows (company, title, date, apply link) with JS while scrolling, and stop once dates go past N days. Read get_page_text if the JS route fails. intern-list is run by Jobright, so its apply links often lead to `jobright.ai/jobs/info/<id>`. Use the same Jobright flow for those, and expect a lot of overlap with the Jobright list.

## 3. Filter and dedupe

Drop: US-citizen-only, clearance, export-control "US person"/ITAR, PhD-only, Master's-only, "must already be authorized to work in the US / no sponsorship incl. TN", BAE (BrassRing login), Motorola/Lenovo (jobs.lenovo.com has no Jobright account creation). Agents re-check the posting text for these too. Dedupe across all three sources by Jobright job ID, then by company + title, and keep 1-2 reqs per company; ByteDance/TikTok max 2. Remove jobs already applied to (Jobright shows "Applied"). Caleb is Canadian (Winnipeg), UofM start Sept 2022, grad April 2028.

## 4. Check in before launching

Show a short summary: N days, count from GitHub, count from Jobright, count from intern-list (new after dedupe), how many filtered out and why, and the planned agent split. If total > ~80, offer A/B/C (all / GitHub + top 50 Jobright / top 40 only) and wait for the pick. Also ask if account creation on login-gated sites (Workday, iCIMS, etc.) is approved this session; quote his answer word for word in every agent prompt.

## 5. Run in parallel

~5 jobs per background agent (model opus, effort low), all launched in ONE message so they run in parallel (50 jobs = 10 agents). Tabs, not windows: the extension can only drive tabs it created, so never open jobs via `open -na` or new windows.

Before launching, write the master job list to the scratchpad as `jobs.md` (company, role, Jobright URL, resume). Each agent appends to it as it goes: the employer application URL the moment it reaches it, then its status.

**Tab group recovery:** all agents share one Chrome tab group, which can vanish. If an agent gets "tab doesn't exist" errors, it calls `tabs_context_mcp`, recreates its tabs with `tabs_create_mcp` from the employer URLs in `jobs.md`, and resumes (re-run Autofill on a job that lost its filled form). If a whole agent dies, relaunch a new agent on its unfinished jobs from `jobs.md`.

Each agent prompt includes:
- its job list with URLs
- the flow: job page -> "Apply with Autofill" -> "Apply Without Customizing" -> employer Apply -> Jobright "Autofill" (dismiss "Did you apply?" with "No, I didn't apply"; if no autofill flow, use "Original Job Post")
- resume rule: firmware/embedded/testing/QA -> `~/Developer/resume/resume_firmware.pdf`, swapped in only AFTER autofill hits 100%, then screenshot to confirm. Everything else keeps `Caleb_Pollreis_Resume.pdf`.
- **NEVER click the final Submit.** Leave every tab open.
- report back: per job, status (ready for review / blocked + reason), employer URL, and anything to flag (salary field filled with $150k, CAPTCHA, email code, permission-denied domain).

## 6. Report

One table: company, role, source, resume used, status, employer URL, flags. Then list what Caleb must do by hand. Save any new durable pitfalls to `jobright-autofill-workflow.md` in memory.
