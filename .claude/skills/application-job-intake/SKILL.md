---
name: application-job-intake
description: Run an Apify Fantastic Jobs run (actor s3dtSTZSZWFtAVLn5) into Andrey's Notion Role Intake database. Fetch the run, score it with the v1.1 rubric, dedupe against live and deleted rows, dry-run for approval, ATS-screen every new row against the CV, then write the pages with Triage filled in and verify. Use whenever Andrey gives an Apify run id or dataset, says "add run X", "intake this run", "load the batch", "write roles from runID", "/application-job-intake" followed by a run id, asks to backfill or consolidate a run into Role Intake, or asks to triage or re-screen Role Intake rows whose Triage is empty. Never writes to Roles, Outreach or Companies; for moving Reviewed intake rows into Roles use application-role-intake instead.
---

# Apify run to Role Intake

This skill turns one Apify run into screened Role Intake rows. It writes only to Role Intake. It never applies to anything.
Promoting rows into the Roles tracker is a different skill (application-role-intake), and nothing here touches Roles.

## Where things live

| Item | Location |
|---|---|
| Role Intake data source (the only write target) | `collection://441379e4-d36a-4d53-b834-57242e0dafb3` |
| Roles (read-only, never write) | `collection://29ca5e5b-5444-4136-ae62-7af42e552cbf` |
| Apify actor | Fantastic Jobs `s3dtSTZSZWFtAVLn5` (career sites, Feed = ATS), pay per event (about USD 0.012 per job plus USD 0.01 per run start). Since 2026-11-22 also the Fantastic Jobs LinkedIn actor `vIGxjRrHqDTPuE6M4` (same fields, `source` = linkedin, Feed = LinkedIn) |
| Helper | `scripts/intake.py` (fetch, prepare, live-sql, dedup, batches, final, show, verify, ledger-add) |
| Scoring and page bodies | `scripts/pipeline.py` (rubric v1.1), `scripts/bodies.py` |
| Direct REST writer | `scripts/nwrite.py` (needs a working `Notion_KEY`) |
| Write ledger | `data/ledger.csv`: every job id ever written. It is the only record of rows Andrey deleted, so commit it after every run |
| Seen list | `data/seen.csv`: rows a run fetched but did not write (since 2026-11-22), with the outcome; dedup skips them later |
| Roles cross-check | `data/roles.tsv` (Company, Role, URL), a snapshot of Roles used to mark Cross-DB matches |
| Screen brief | `references/screen_brief.md` |
| Connector writer brief | `references/writer_brief.md` |

## Ground rules

These come from Andrey's standing instructions and from mistakes in earlier runs.

- **Dry run first, then wait.** Fetch, score and dedupe, report, and write nothing until Andrey approves the write.
  The approval covers that batch only.
- **Role Intake only.** Never create or modify anything in Roles, Outreach or Companies, even when a row matches one.
- **Secrets.** `APIFY_TOKEN` and `Notion_KEY` come from the environment. Never print them or write them into a file, page,
  log, commit or URL shown to the user. Use a generic User-Agent; never put Andrey's name or email in a header.
- **Respect deletions.** A job Andrey deleted from Role Intake stays deleted: neither the same posting nor the same role
  (same dedup key) comes back. The ledger is how deletions are detected (ledger rows that are no longer live).
- **No duplicates.** Andrey's rule since 2026-10-04: skip any row whose posting or dedup key is already live, and in-batch
  duplicates. Report what was skipped; do not write it with a Duplicate flag.
- **Languages, public sector, defence and security are always Skip** (Andrey, 2026-10-12). Any role that requires a
  language other than English, whose patch, accounts or required track record is public sector or defence (government,
  blue light, NHS, public education, defence), or that is a security or cyber sale (security product, security vendor,
  or security expertise required) gets Triage = Skip with a score of 55 or lower. Its Triage Reason starts with
  `LANGUAGE:` or `PUBLIC/DEFENCE/SECURITY:` so it can be filtered in Notion. Filtering on "contains PUBLIC/DEFENCE" also
  catches rows tagged before security was added. The screen brief tells screeners to apply it, and `intake.py final`
  enforces it: tagged reasons are forced to Skip, and the rule is forced on titles that name a language, a public or
  defence patch, or security, and on companies whose industry is "Computer and Network Security" or "Security and Investigations" (physical security counts as security since 2026-11-22). A language that is only
  "a plus", or security listed as one option among several, does not count. List these rows separately in the report.
  The rule applies to new batches only. Rows written before 2026-10-12 keep their untagged reasons, and Andrey chose
  not to retag them, so do not apply it to older rows unless he asks.
- **No Assessment section.** Pages carry Snapshot, Requirements and Full JD only (Assessments were removed on 2026-09-28).
- **Check the schema before writing.** Fetch the data source and drop any property it no longer has. Machine Verdict and
  Rubric Version were removed on 2026-10-04; `intake.py show` and `nwrite.py` already leave them out. If a new property
  appears, leave it empty.
- **Keep Andrey's fields alone.** Human Verdict and Noise Reason are his. Never set or change them. Both (and a Button
  property added on 2026-11-01) were gone from the schema on 2026-11-09; neither writer sets them, so nothing breaks, but
  the blind accuracy check under "Re-screen rows with empty Triage" needs Human Verdict and cannot run without it.

## Procedure

Use a work directory outside the repo (the session scratchpad, or `./intake_work`) and pass it as `--dir` every time.
Below, `I` means `python3 <skill>/scripts/intake.py --dir <work dir>`.

### 1. Fetch and score

```
I fetch <run>
I prepare <run> --date <today YYYY-MM-DD>
```

`fetch` prints status, cost, the date_created spread and the actor input. Note the timeRange and the number of
excluded industries. If Andrey gives a dataset id instead of a run id (2026-11-22: 0QxyEZKGox1VT4vlQ), `fetch`
resolves it to its run and prints the run id; use that run id for every later step and in the ledger. `prepare` prints machine verdicts and hard fails. It lists every "Management track",
"Wrong location/US leak" and "FTC/contract" hard fail with its evidence line. Read those: the rules misfire on phrases
like "team of Account Executives", "headquartered in California", US salary bands inside UK postings or "Federal Trade
Commission". A misfired row scores 0,
but the ATS screen still judges it properly.

### 2. Dedupe against Notion

When the Notion token works, the simplest path is `I live-rest <run>`: it reads every live row's job id and dedup key
over the REST API (read-only, about 13 requests) and writes `live_<run>.txt` directly. Use it for big runs (1,000 rows
on 2026-11-22). Otherwise use the connector queries:

```
I live-sql <run>
```

This prints read-only queries: query 1 with job ids inline, then one or more key queries with a PARAMS line.
Run each through `mcp__Notion__notion-query-data-sources` with data_source_urls
`["collection://441379e4-d36a-4d53-b834-57242e0dafb3"]`. Pass the PARAMS list as `params`. Do not inline the keys:
they contain quotes, dashes and pipes that break the call. Paste each returned `live` string as its own line into
`<work dir>/live_<run>.txt`, then:

```
I dedup <run> --live <work dir>/live_<run>.txt
```

The output groups rows as new, same role as a live row, same role as a deleted row, same JD as a live row, same JD as
a deleted row, posting already live, posting deleted by user and in-batch duplicate. Only "new" rows go forward.
In-batch duplicates include postings whose job description text is identical under another title or job board (for
example Rithum and "Rithum LinkedIn Board"); the copy with the higher machine score, then the shorter company name, is
kept. "Same JD" compares against the `jd_hash` column of the ledger, so a posting that returns under another title in a
later run is caught (Build Technologies "Account Executive" on 2026-11-01, a week after its "Senior Account Executive"
twin was written). The column was added on 2026-11-01, so rows written before 2026-10-18 have no fingerprint.

### 3. Dry-run report, then stop

Report in a short table: run size and cost, the dedup split, the skipped matches by company, the top machine-Strong
new rows, hard-fail misfires spotted in step 1, and anything odd (very old Posted dates, schema changes, a dead token).
Ask whether to write and screen. Wait for the answer.

### 4. ATS screen (after approval)

**Rule Skips before screening (when Andrey asks, as on 2026-11-01: "move Skips to Intake Status Skipped and run the
ATS screen for the rest").** Decide the language and public/defence/security Skips first and do not screen them.
They are the titles the rule catches (`hard_skip` in intake.py: a language or "speaking" in the title, a public,
defence, government, NHS or security patch, or the industry "Computer and Network Security" or "Security and Investigations"). Add titles that name a
language market (DACH, Nordics, France and so on) only when the JD makes that language required. Coursera DACH said
German was "a plus, but not essential" and was screened. Write them to `<work dir>/screen/verdicts_<run>_rules.txt`
before running `batches`, one line each: `Kxxx|-|Skip|TAG reason; not screened.`. The key is `K` plus the row's
zero-padded index in `towrite_<run>.json`. `batches` leaves these keys out. `final` writes them with an empty ATS
Score and Intake Status = Skipped. JD-only judgement calls, such as a security vendor whose title does not say so,
stay with the screen.

```
I batches <run> --size 26
```

Save the CV as plain text in `<work dir>/cv.txt`. The source is the CV Andrey attached or the project knowledge. If
neither is there (container resets wipe earlier uploads), read the base CV from Dropbox with the Dropbox fetch tool by
its file id `id:4cig3WdnTVcAAAAAAAYjxg`. Use the id, not a path: the file moved from `/Job/_lokot_andrey_CV.docx` to
`/3 Work/Career/CV – Master/_lokot_andrey_CV.docx` and was updated on 2026-11-08 (GCP and Gemini tools, Microsoft
partner revenue, Finastra expansion deal size, SAS awards, speaking). That is the base CV every screen since 2026-09-24
has used, in its latest version. Tailored and older variants (`Andrey_Lokot_CV_ext.docx`, `Andrey_Lokot_CV_.docx`, and
per-company copies) exist elsewhere in Dropbox; use one of those only if Andrey says so. Leave out the contact line, which screeners do not need. Ask only if none of these can be read. Extract real text: from a .docx, read the paragraphs (python-docx, or strip every `<...>` tag from
`word/document.xml` and collapse whitespace) and check that the file has no `<w:` tags left. On 2026-10-04 a CV file
that still held Word XML made searches miss "KPMG" and "NRR of 110%+", and two accurate screen reasons were wrongly
"corrected". Then spawn one subagent per batch in parallel (about 25 to 50 rows each). Give each the paths to
`references/screen_brief.md`, `cv.txt`, its batch file, and its output file `screen/verdicts_<run>_<n>.txt`.
Without subagents, screen the batches yourself in order.

When the verdicts are back, check them before trusting them:
- Read every Pursue reason and every reason that cites a figure or employer. Confirm each claim against the plain-text
  `cv.txt`, and fix only claims you have confirmed are absent. Search for the key term on its own (for example `KPMG`,
  `110`), not a long phrase, before concluding a claim is invented.
- For every Skip whose reason is a language, and every Pursue with a language flag, read the language sentence in the
  full JD (`run_<run>.json`). "Advantage" or "not a requirement" means it is not a gap.

Then merge:

```
I final <run>
```

This fails if any row lacks a verdict, and warns when a score falls outside its verdict's band. It also applies the
language and public/defence Skip rule and prints a `FORCED` line for every row it had to tag itself.

When Andrey asks for Skips to go to Skipped (he did on 2026-11-01 and 2026-11-09), run `I final <run> --skip-status`:
every screened Skip is then written with Intake Status = Skipped, so no update calls are needed afterwards. Rows he
asks to keep visible (the SAS roles on 2026-11-01) are set back to New in `final_<run>.json` before writing.

Current default write rule (since 2026-11-22, confirmed 2026-12-06): write only screened rows that are not Skip and score
above 60, Borderlines included; put everything else on the seen list (`seen-add`). Andrey reviews the Borderlines
himself and often sets them to Skipped or deletes them (kept 6 of 73 on the LinkedIn run, 0 of 12 on run
omFye9zfpxjEtbDmu), but asked to keep writing them. Still ask at the dry run, since he has changed this per run before.

### 5. Write

Test the token first: GET `https://api.notion.com/v1/data_sources/441379e4-d36a-4d53-b834-57242e0dafb3` with `Notion_KEY`.

- **Token works (fast path; working again on 2026-11-09).** Write the rows with
  `cd <work dir> && python3 <skill>/scripts/nwrite.py final_<run>.json wrote_<run>.txt 0 <n>`.
  For large batches, run four ranges in parallel. The log makes it resumable. If a write fails after the page was
  created (partial_page in the output), archive that page rather than retrying blindly.
- **Token fails (401 since 2026-09-28, connector path).** Split the rows into ranges of about 12 and spawn one writer
  subagent per range, briefed with `references/writer_brief.md`, the intake.py path, the work dir, the run id, the range
  and a log file. Writers copy bodies with a JSON dump, not by retyping.

### 6. Verify

Query the result through the connector:

```sql
SELECT (SELECT count(*) FROM "collection://441379e4-d36a-4d53-b834-57242e0dafb3") AS total,
       (SELECT count(*) FROM (SELECT "Source Job ID" FROM "collection://441379e4-d36a-4d53-b834-57242e0dafb3"
         WHERE "Source Job ID" IS NOT NULL GROUP BY "Source Job ID" HAVING count(*)>1)) AS dup_sids,
       (SELECT group_concat("Source Job ID" || ':' || coalesce("Triage",'') || ':' || coalesce("ATS Score",'') || ':' ||
         coalesce("Intake Status",''), '|')
         FROM "collection://441379e4-d36a-4d53-b834-57242e0dafb3" WHERE "date:Fetched:start" = '<today>') AS new_rows
```

Save `new_rows` to `<work dir>/got_<run>.txt` and run `I verify <run> --got <work dir>/got_<run>.txt`.
Expect `total` to equal the previous count plus the rows written, and `dup_sids` = 0. Fetch one written page and check it
has no Assessment section and its body is intact.

### 7. Record and report

```
I ledger-add <run>
I seen-add <run>
```

`seen-add` records in `data/seen.csv` every new row of the run that was not written (screened below the bar, a Skip
that was not written, a hard fail that was not screened, a rule Skip, or a repeat dropped by hand, with the reason taken
from `dropped_<run>.json`). Dedup then reports those roles as "seen before, not written" in later runs, matched by job id,
dedup key, JD fingerprint or loose key, so they are not fetched into the write set or screened again (Andrey, 2026-11-22).
Before running it, put every repeat you dropped by hand into `dropped_<run>.json` (sid to reason). To let a role back
in, delete its line from `seen.csv`. Commit `data/ledger.csv` and `data/seen.csv`, so the next session can still tell
which rows Andrey deleted and which were already seen. Then report:

| Section | Content |
|---|---|
| Result | Rows written, new database total, verification outcome |
| Weakest point first | Misfired hard fails among Pursue rows; screen reasons corrected; anything not verified |
| Screen split | Pursue / Borderline / Skip counts |
| Pursue table | Role, company, ATS score, machine Fit Score (mark 0s caused by misfires) |
| Hard Skips | Rows tagged `LANGUAGE:` or `PUBLIC/DEFENCE/SECURITY:`, with the language or sector named |
| Other Skip themes | Junior seats, missing specialisms, agencies and so on |
| Housekeeping | Token state, schema changes, empty rows noticed |

## Other jobs this skill covers

- **Re-screen rows with empty Triage.** Query `WHERE "Triage" IS NULL` for the job id, Human Verdict and page url. Build
  batches from the stored run files: `batches` needs `towrite_<run>.json`, so write a small list for those ids. Screen them,
  then set only Triage, ATS Score and Triage Reason with `mcp__Notion__notion-update-page` (command
  `update_properties`). Rows Andrey has already labelled double as a blind accuracy check: report screen versus Human
  Verdict as a small confusion table.
- **Backfill runs** (timeRange 6m): same steps. `timeRange` filters on date_created, not date_posted, so old postings
  come back. Keep them; Andrey filters later.
- **Searches outside the UK** (2026-11-22, run Gbj0R7MZlbkJOikJy: France and Paris). Andrey's instruction: skip where
  French fluency is required. Before screening, split out every row whose JD requires the local language, is written
  in it, or names it in the title (`fluent`, `native`, `courant`, `maîtrise` near the language; read each match, since
  "French a plus" also matches). Record them in `dropped_<run>.json` with the reason, so `seen-add` puts them on the
  seen list, and leave them unwritten. Tell the screeners in their prompt that the country is not a location gap for
  that run. The machine Fit Score docks non-UK roles (its location points only reward the UK), so rank by Triage.
  Write only non-Skips above 60, as for the big LinkedIn run.
- **Big LinkedIn runs** (2026-11-22, run RQzWJyrDYNof2RTr9: 1,000 rows, 6 months, no industry exclusions). Most rows are
  recruitment-agency postings (hard fail "Staffing poster"). Andrey's instruction for that run: screen only rows without
  a hard fail and outside the title rule, and write only screened rows that are not Skip and score above 60. Merge with
  `I final <run>`, keep `final_all_<run>.json`, filter `final_<run>.json` to those rows, then write, verify and
  ledger-add as usual. LinkedIn copies of job-board roles often carry another company spelling ("Aircall" vs
  "Aircall.io, Inc.") or a third party's name (Wello Worldwide reposting Emplifi); dedup catches the first
  ("same role as a live row (other spelling)"), but reposts under another company and reworded titles (HASH "Sales Lead"
  vs "Enterprise Sales Lead") need a look at the top rows before writing.
- **Refresh `data/roles.tsv`** when Roles has changed a lot: read Company, Role Title and the page url from Roles with a SQL
  query (read-only) and rewrite the file. It only drives the Cross-DB match note on pages.

## Known issues (as of 2026-11-01)

- `pipeline.py` hard-fail rules: "Management track" fires on body text such as "team of Account Executives" and "people
  management skills". "Wrong location/US leak" fires on US headquarters lines, US legal boilerplate and US salary bands in
  UK postings. In the last two runs this put four Pursue rows at Fit Score 0. A fix (title-only management check; ignore
  boilerplate and roles with a UK location) has been proposed and is not applied yet. Until then, rank by Triage, not
  Fit Score.
- Founding and leadership searches (run HwHKbpkY8NNiJSaWW on 2026-11-01: founding, first-hire, GTM Lead, Sales Lead and
  Head of Sales titles, posted from 8 August) score almost entirely as Noise: "Management track" fails every Head of
  Sales title. The screen brief judges player-coach and first-hire seats on fit (Andrey, 2026-11-01), so the Triage is
  the only usable ranking for these runs.
- Two runs written on the same day share a Fetched date, so the verify query returns both. `verify` ignores rows the
  ledger already holds for another run.
- The "FTC/contract" rule also matches "FTC" as in the US Federal Trade Commission (scam-warning footers, seen on
  Insurity on 2026-10-18). Check the evidence line `prepare` prints before trusting an FTC hard fail.
- The machine scorer reads "insurance" in benefits text as an FSI signal.
- Connector writes can normalise long dashed lines and non-breaking spaces in job text. This is cosmetic.
- The screen's main blind spot: Andrey sometimes rates AI and data companies Strong even when they ask for a vertical he
  hasn't sold into. On the Partial pool, two of three such roles were screened Skip. Mention Skip rows from those companies
  rather than burying them.
- Reposts under a slightly different title escape dedup ("Enterprise Lead AE – UKI" against a live "Lead AE – UKI
  (Mid-Market & Enterprise)", run a54KLr7fUfAydS9MD on 2026-12-06). Before the dry-run report, list every new row whose
  company already has ledger or seen rows, with each match's status (live, deleted, seen outcome). For live matches,
  compare the JD bodies (Notion block text against the new body with difflib; 0.75 or more is a repost). Report the
  likely twins with the default to drop them; Andrey dropped all four that day, including twins of rows he had deleted,
  Promoted or Skipped. Record dropped twins in `dropped_<run>.json` and remove them from `towrite_<run>.json` before
  `batches`, so `seen-add` records them.
- `TITLE_PUBLIC` catches "Gov't", "Govt" and "Governments" since 2026-12-06 (Canva "Gov't & Healthcare", SpaceX "Global
  Governments" slipped past `\bgovernment\b`).
