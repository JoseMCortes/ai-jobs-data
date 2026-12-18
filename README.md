# AI jobs data

Open figures on the AI job market from [Neural Roles](https://neuralroles.com), a job board that reads open jobs
straight from company careers sites (Greenhouse, Lever, Ashby, Workable, SmartRecruiters and others) and a few job
aggregators, every few hours.

The same figures, with charts and explanations, are on the [AI jobs data page](https://neuralroles.com/en/ai-jobs-data)
and in the [hiring insights reports](https://neuralroles.com/en/hiring-insights).

**License: [CC BY 4.0](LICENSE).** Use them freely, including commercially. Please cite
"Neural Roles (neuralroles.com)" and link to https://neuralroles.com/en/ai-jobs-data.

## Files

| File | What it holds | Updated |
|---|---|---|
| [`data/latest/ai-jobs-data.csv`](data/latest/ai-jobs-data.csv) | Technical AI jobs open today: by country, pay, juniors, remote, skills, titles, top hirers, AI training pay | monthly |
| `data/YYYY-MM-DD/ai-jobs-data.csv` | The same file as it was on that date | monthly |
| [`data/ai-share-of-hiring-daily.csv`](data/ai-share-of-hiring-daily.csv) | Share of all open jobs on the employer careers sites we read that are AI roles, per day | monthly (daily rows) |

### ai-jobs-data.csv

Long format: `section,key,metric,value`. The first line is a comment with the date.

| section | key | metric |
|---|---|---|
| `countries` | ISO country code | `open_ai_jobs` |
| `pay_transparency` | country | `share_with_salary` (0-1) |
| `juniors` | country | `share_entry_or_intern` (0-1) |
| `remote` | country | `share_remote` (0-1); for `ES` also `remote_jobs_open_to_spain`, `jobs_in_spain` |
| `experience` | seniority | `median_min_years`, `jobs_stating_years`, `jobs_asking_3_or_more_years` |
| `pay_by_country` | country | `median_usd_per_year` |
| `pay_us`, `pay_us_by_level`, `pay_us_by_skill` | all / level / skill | `median_usd_per_year` (US jobs with published pay) |
| `top_hirers`, `ai_labs` | company | `open_ai_jobs` |
| `job_titles` | title family | `share` of open AI jobs (0-1) |
| `skills_world`, `skills_spain` | skill | `share` of open AI jobs asking for it (0-1) |
| `ai_training_pay` | field (medicine, law, coding...) | `median_usd_per_hour` of AI training jobs |

Minimum samples: a country needs 150 open AI jobs, a salary median 30 jobs with pay (100 for a skill), an AI
training field 20 hourly rates.

### ai-share-of-hiring-daily.csv

`date,companies,open_jobs,open_ai_jobs,ai_share`. Employers only (recruitment agencies, job sites and gig
marketplaces left out). It is a **lower bound**: only titles that look like AI work are read by our classifier, so
roles with generic titles (e.g. "Member of Technical Staff" at AI labs) are undercounted. Say "at least".
Daily counts start on 2026-12-15.

## Method and limits

- **Technical AI jobs**: roles that build or run AI systems (ML engineers, AI engineers, data scientists, research,
  MLOps...), classified by a language model from each job's title and text. Non-technical AI roles (AI product,
  sales, governance) and AI training work (data annotation, expert evaluation) are counted apart.
- **Open today**, not jobs posted in a period. Duplicates of the same job across boards are merged; ads first
  published over 180 days ago are left out.
- **Pay** is the top and bottom of the range the ad publishes, converted to US dollars a year; medians use the
  midpoint.
- **Coverage is partial and changes**: these are the jobs we track, not the whole market. Our counts move when we
  add or lose sources (for example, Workday-hosted careers sites have been unreadable for us since November 2026).
  Compare shares rather than totals, and across dates keep in mind what changed in our sources.

Questions or corrections: info@neuralroles.com
