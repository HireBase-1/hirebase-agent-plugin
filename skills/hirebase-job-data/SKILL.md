---
name: hirebase-job-data
description: Use Hirebase for live job postings, hiring companies and job-market numbers. Use when the user wants to find open jobs, see who is hiring for a role or skill, look up a company's open roles or profile, compare salaries, or get hiring trends for a title, skill, industry or location.
---

# Hirebase job data

Hirebase gives you live job postings gathered straight from company career sites, plus company profiles and job-market numbers. Every call counts against the user's own Hirebase plan, so pick the cheapest tool that answers the question.

## Pick the right tool

- **Counts, salaries, top hiring companies, trends:** call `job_market_insights` once instead of paging through `search_jobs`. One call returns salary percentiles, pay by experience level, top companies and more for any set of filters.
- **A list of jobs:** `search_jobs`. Use filters (title, location, remote, salary, experience, company, posting date) or a plain-language query. Ask for only as many rows as the user needs.
- **One job in full:** `get_job` with an id from `search_jobs`.
- **Companies:** `find_companies` to search by industry, size, headquarters or funding stage, or to match company names or domains the user gives you. Then `get_company` for one profile by slug.
- **Hiring manager or recruiter for a posting:** `find_hiring_contacts`. It costs real money per successful search, so use it only when the user asks for contacts. It works only when the server is connected with an API key, not with sign-in.
- **Plan and remaining allowance:** `get_account`. Check it before a large pull.
- **Something looks wrong** (closed posting, wrong field, missing company): `report_problem`.

## Good habits

1. Start narrow. Add the filters the user gave you before widening the search.
2. Show each job's title, company, location, posting date and application link. Link to the posting rather than pasting long descriptions.
3. Say which filters you used, so the user can adjust them.
4. If a tool says the plan's allowance is used up, tell the user and point them to https://www.hirebase.org/pricing. Do not retry.
5. If the connection asks for sign-in, ask the user to sign in with their Hirebase account (free sign-up at https://app.hirebase.org).

Full tool reference: https://www.hirebase.org/docs/mcp-server
