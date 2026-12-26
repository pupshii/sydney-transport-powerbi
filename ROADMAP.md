# Roadmap

The plan from data collection to a finished report. Data collection started
around 22 December 2026, and that date drives the timeline.

| When | Milestone |
|---|---|
| December 2026 | Repos set up, collection running, safeguards in place |
| ~24 December | Test export: data model built with 1–2 days of data |
| Mid-January 2027 | **Version 1:** full report with 3+ weeks of data, week-on-week change |
| Early March 2027 | **Version 2:** January and February complete, month-on-month change |

## Phase 1: Set up the repos
- [x] Create this repo with the build guide, theme and README template
- [x] Move the report kit out of OzWatch and link the two repos to each other
- [ ] Pin both repos on the GitHub profile

## Phase 2: Make sure the data is being collected
- [ ] Update the OzWatch server so the export includes map colours (`git pull`, then `docker compose down`, `build`, `up -d`)
- [ ] `/health` shows a recent `activity_last_snapshot`, and every source's `last_success` is today
- [ ] Server load average stays under about 1.5 (`uptime`)
- [ ] Uptime alert on `/health`, so an outage can't silently create gaps in the data
- [ ] Google Cloud billing budget alert

## Phase 3: Test export (~24 December)
- [ ] Export and download the 4 CSVs (see OzWatch's `docs/powerbi.md`)
- [ ] Power BI Desktop running on Windows (a PC, a uni lab or a virtual machine)
- [ ] Load the CSVs, build the star schema, add the 3 core measures ([build-guide.md](build-guide.md) steps 1–3)
- [ ] Sanity checks pass: buses at 8 am in the hundreds to low thousands, and shares adding to 100%

## Phase 4: Keep collecting (weekly)
- [ ] Check `/health` weekly and note any outage dates for "known gaps"
- [ ] Export weekly and keep the CSVs as a backup (the data only lives on the server)

## Phase 5: Build version 1 (mid-January)
- [ ] Export fresh data and refresh the report
- [ ] Build the full page: title and data-range subtitle, slicers, 4 KPI cards (week-on-week %), trend line, category bar chart, optional day × hour heatmap
- [ ] Rerun the sanity checks ([build-guide.md](build-guide.md) step 6)

## Phase 6: Analyse and write the findings
- [ ] Answer the 3 business questions with real numbers
- [ ] Note the school holiday effect: late December and January are holidays, so a rise when school returns in February is a finding, not an error

## Phase 7: Package for GitHub
- [ ] `OzWatch-Transport.pbix`
- [ ] `OzWatch-Transport.pdf` (for visitors without Power BI)
- [ ] Screenshots: `report.png`, `report-weekend.png`, `model.png`
- [ ] CSV snapshot in `data/`
- [ ] README filled in: dates, row counts, findings, known gaps

## Phase 8: Use it in the job search
- [ ] Resume line based on the real findings
- [ ] Optional LinkedIn post: one screenshot and one finding
- [ ] Add the findings to the interview guide and rehearse the BI questions

## Phase 9: Version 2 (early March)
- [ ] Export with January and February complete
- [ ] Switch the KPI card to month-on-month % and the trend axis to months
- [ ] Update the screenshots and findings
