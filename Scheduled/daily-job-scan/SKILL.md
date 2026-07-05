---
name: daily-job-scan
description: Daily job scan
---

Use the job-scoring-rubric skill.

Search for new job listings posted in the last 24 hours matching my target roles 
and location preferences from CLAUDE.md. Search across:
- Indeed (use the Indeed connector)
- LinkedIn and Seek (use the Apify job scraper)
- Web search for any major employer career pages I should check

Score each listing using the rubric. Output a markdown shortlist file named 
shortlist_[YYYY-MM-DD].md to the output folder, ordered HIGH PRIORITY first.

Then use the notion-sync skill to add any HIGH PRIORITY or APPLY SOON roles 
to my Notion board with Status = "Spotted".

Append the job log table in CLAUDE.md with today's scan summary (date, count found, 
count shortlisted).