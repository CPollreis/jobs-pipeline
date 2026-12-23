---
name: apply-jobs
description: Caleb's job-application pipeline. Collects internships posted in the last N days from every source (SimplifyJobs, speedyapply SWE + AI, vanshb03, intern-list.com), then tailors a resume per posting, fills each form with the AutoInternship extension and tracks everything, one subagent per posting. Use when Caleb says "apply to jobs from the last X days", "apply jobs 3", "run applications for the past week", or dictates anything like "apply for the last five days".
argument-hint: "<number of days, spoken or typed, e.g. 'last five days' or 3> [fill all | submit]"
---

# Apply to recent jobs (last N days)

This skill is the front door. It builds the queue, then hands off to the `internship-application` skill's batch run, which does eligibility, tailoring, filling, records, submitting and tracking. Repo: `~/dev/apply-pipeline` (read its README for layout). Job-search folder (`<folder>` below): `~/dev/apply-pipeline/workspace`. Python: `~/dev/apply-pipeline/.venv/bin/python`. Engine skill folder (`<skill>`): `~/dev/apply-pipeline/skills/internship-application`.

Caleb triggers this by voice dictation, so the argument is free text.

## 0. Browser: Claude in Chrome only

All browser work uses Claude in Chrome (`mcp__claude-in-chrome__*`), never the built-in browser or computer use. Load the tools in ONE ToolSearch call: `select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__find,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__file_upload,mcp__claude-in-chrome__form_input,mcp__claude-in-chrome__browser_batch`.

Start Chrome first (it's usually closed): `open -a "Google Chrome"`, then `tabs_context_mcp` with `createIfEmpty: true`. If the extension isn't connected, wait ~5s (Monitor until-loop, not sleep) and retry up to 4 times; then tell Caleb to check Claude in Chrome is on and signed in, and stop. The AutoInternship extension must be loaded unpacked from `~/dev/apply-pipeline/extension` (README, "Setup"). It is the only autofill this pipeline uses: never use Jobright's job feed, autofill, account creation or side panel (Caleb's subscription ended).

## 1. Get N (days) and the mode

Parse `$ARGUMENTS`:
- Digits or number words ("three", "a couple" = 2, "a few" = 3). "today"/"24 hours" = 1, "a week" = 7, "two weeks" = 14, "a month" = 30, hours / 24 rounded up.
- Dictation noise is normal ("for"/"four", "to"/"two"). If the only number word is "for"/"to", ask.
- No number: ask once, "How many days back?" and wait.
- Mode (internship-application SKILL.md, "Modes"): Review by default; "fill all" / "submit" only if Caleb says so in this request.

Echo: "Pulling jobs posted in the last N days (mode: Review)."

## 2. Collect the queue (all sources, last N days only)

All of these append to `<folder>/jobs.txt`, one line per posting, in the engine's note format: `<link>  # <Company> | <Role> | <Location> | posted <YYYY-MM-DD>`.

**GitHub lists (SimplifyJobs, speedyapply SWE + AI, vanshb03):**
```
cd <skill> && <python> scripts/find_internships.py --folder "<folder>" --days N --append
```
No `--limit`. Default filters come from profile.json (`roleTypes`, `skipCompanies`). It skips LinkedIn, closed listings and anything already tracked or queued.

**intern-list.com (updated daily):** each category is an Airtable shared view. Open these in a Chrome tab (Canada first):
- CA Engineering and Development: `https://airtable.com/embed/app742LMLO7tQP9dO/shrayOx4h0UMsWgfs`
- CA Software Engineering: `https://airtable.com/embed/app742LMLO7tQP9dO/shrnuGuK0LFqso8vt`
- CA Machine Learning and AI: `https://airtable.com/embed/app742LMLO7tQP9dO/shrUtHuyzXodJCjTv`
- US Engineering and Development: `https://airtable.com/embed/appmXHK6JoqQcSKf6/shruwVkAKPjHFdVJu`
- US Software Engineering: `https://airtable.com/embed/app17F0kkWQZhC6HB/shrOTtndhc6HSgnYb`
- US Machine Learning and AI: `https://airtable.com/embed/appjSXAWiVF4d1HoZ/shrf04yGbrK3IebAl`

Always pull ALL SIX views, Canada AND United States, every run; never stop after the Canadian ones, and report per-country counts in step 4. The US views are large (hundreds of rows per day), so keep the collected rows in `localStorage` across navigations, pre-filter titles to Caleb's roles in JS, and hand the rows to the shell through a small local receiver (POST to `http://127.0.0.1:<port>`) rather than printing them, since JS tool output truncates around 1 KB and blocks URLs with query strings. Airtable cells: header names come from `.cell.header[data-columnid]`, row cells from `[data-rowid] .cell[data-columnid]`.

If a link breaks, reload intern-list.com and read the fresh `airtable-link` attributes on its category headings. Sort by date newest first, collect rows (company, title, location, date, apply link) with JS while scrolling, stop once dates pass N days; fall back to get_page_text. Some of its links go to a `jobright.ai/jobs/info/<id>` page: open it only to read the employer's application link ("Original Job Post", or the apply URL in the page's data) and queue that. If it shows none, find the same role on the company's careers site; if that fails too, leave the job out and count it in step 4. Never queue a jobright.ai link.

Append the intern-list lines above `# done` with a short script (never by hand-editing hundreds of lines), skipping links already in jobs.txt.

## 3. Tidy and dedupe

```
cd <skill> && <python> scripts/find_internships.py --folder "<folder>" --tidy
```
This dedupes against the tracker and the queue (same link, job ID, or company + role), drops non-internships and graduate-only titles, and sorts best-known companies first with the 2-per-company limit. ByteDance/TikTok: at most 2 total. The real eligibility screen happens in the batch run (fetch_posting.py's screen plus SKILL.md step 2, with `references/site-notes.md`).

## 4. Check in before launching

One short message:
- N days; new postings by source (GitHub lists, intern-list) and the total queued after tidy.
- If the total is over ~40, offer A/B/C: (A) all of them, (B) top 40 by the queue order, (C) top 20. Wait for the pick.
- Ask: "Can the agents create accounts on login-gated sites (Workday, iCIMS, etc.) this batch?" Wait for an explicit answer. Quote it word for word on every filling prompt's `Accounts:` line; with no clear yes, use `not approved`.

## 5. Run the batch

Read `<skill>/SKILL.md` ("Batch runs") and `<skill>/references/batch.md`, then follow them exactly with N = the number Caleb picked: tidy is done, so go straight to `fetch_posting.py --jobs ... --pick`, in waves:

**Waves of 20 (for any N over 20).** Never fetch the whole queue up front: the fetch reads one posting at a time and prints nothing until it ends. Run `--pick 20` first and start tailoring that wave at once; while those agents work, run the same call with `--refill` and `20` (same `--out-dir`); repeat until N are taken or the queue ends. No job gets two agents:
- Only this conversation runs `--pick`/`--refill`. Subagents never pick or read jobs.txt to choose work; each gets exactly one posting.
- One pick call at a time, always with the same `--out-dir`, so `--refill` passes over everything this batch already picked.
- Before starting a subagent, check its link and company + role against every posting already handed out in this batch; drop a match.
- batch.md's five-refill limit doesn't count these waves; it still applies to refills for postings that drop out.

**Resumes.** Every resume is built from the master, `~/dev/resume/resume.tex` (all content), in the one-page layout of `~/dev/resume/resume_autonomous.tex` (format only). Never upload or start from the content of a premade variant. Tailoring prompts carry both paths, as batch.md's prompt does; the rules are in tailoring.md, "Caleb's sources".

One subagent per posting for tailoring, then one per application for filling, as batch.md says. Add to every filling prompt:
- the `Accounts:` line from step 4;
- "Read <skill>/references/site-notes.md."

Cover letters and written answers only when required (tailoring.md, "Cover letter"). Never click Submit unless Caleb chose Submit mode in this request.

## 6. Report and learn

Report as batch.md step 8 says. Then add any new durable pitfall to `<skill>/references/site-notes.md` (dated), so the repo keeps the knowledge.
