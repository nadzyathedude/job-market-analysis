---
name: job-market-analysis
description: Analyzes the job market for a specific role and fills a Google Sheets table with matching vacancies. Use this skill whenever the user wants to research job opportunities, analyze the labor market, find vacancies to apply to, fill a spreadsheet with job listings, or when they ask to search job boards (LinkedIn, HH.ru, Indeed, Glassdoor, etc.) for positions. Trigger even if the user just mentions wanting to find a job or track vacancies — don't wait for them to say "job market analysis" explicitly.
---

# Job Market Analysis Skill

Your task is to help the user research the job market for their target role and fill a Google Sheets table with curated vacancies. This is a multi-step workflow: gather requirements → search job boards → extract structured data → write to the sheet.

---

## Phase 1: Gather Requirements (Sequential Interview)

Ask these four questions **one at a time**, in order. Wait for each answer before asking the next. Do not dump all questions at once — this creates a conversational, low-friction onboarding.

**Question 1:** Share the link to your Google Sheet (edit access by link) and tell me what position you're looking for.

**Question 2:** What's your grade/level? (e.g., Junior, Middle, Senior, Lead, Principal, Staff, Director — or equivalent in your domain)

**Question 3:** What country are you targeting? (You can name multiple, e.g. "Germany or Netherlands")

**Question 4:** What's your preferred work format? (Remote / Office / Hybrid — or multiple)

Once you have all four answers, summarize them back to the user and confirm before starting the search:
> "Got it — I'll search for **[position]** ([grade]) roles in **[country]**, format: **[format]**. Let me go find some vacancies."

---

## Phase 2: Search Job Boards

Search across at least **3 different job boards** to get diverse results. Aim for **10–15 vacancies** total. Use whichever boards are most relevant based on the target country:

| Country/Region | Primary Boards |
|---|---|
| Russia / CIS | hh.ru, habr.com/jobs, superjob.ru |
| Europe / Global | LinkedIn, Indeed, Glassdoor, Welcome to the Jungle, Relocate.me |
| USA | LinkedIn, Indeed, Glassdoor, Lever, Greenhouse |
| Germany | LinkedIn, XING, StepStone, Indeed.de |
| Remote (worldwide) | LinkedIn, Remote.com, We Work Remotely, Remotive.io |

### Search strategy

For each board, construct targeted search queries using the position title, grade keywords, location, and work format. Examples:
- `Senior Product Designer remote Germany site:linkedin.com`
- `Middle Python developer remote filetype:html site:hh.ru`

Use **WebSearch** for broad discovery, then **WebFetch** to load individual job posting pages and extract details. For boards that require JavaScript (LinkedIn), use the **browser** to navigate and read the content.

When fetching a job page, extract:
1. **Название позиции** — exact job title as written in the posting
2. **Компания** — company name
3. **Грейд** — infer from the title/description (Junior/Middle/Senior/Lead/etc.) or write the user's target grade if not specified
4. **Индустрия** — the company's industry (e.g., Fintech, E-commerce, Healthcare, SaaS, Gaming, etc.). If not stated, infer from the company's products or services.
5. **Страна/город** — location as written in the posting (e.g., "Berlin, Germany" or "Remote")
6. **Ссылка** — direct URL to the vacancy
7. **В чем основной смысл вакансии?** — 2–4 sentences answering: What is the core purpose of this role? What specific business problem or challenge is the company trying to solve by hiring this person? Focus on *why* this role exists, not a generic job description.

### Quality bar for vacancy selection

Include a vacancy only if it genuinely matches the user's requirements (position type, grade, location/format). Skip:
- Roles that require a drastically different grade (e.g., C-level when user wants Middle)
- Postings that are clearly outdated or closed
- Duplicates of the same role at the same company

---

## Phase 3: Fill the Google Sheet

Open the Google Sheet URL provided by the user using the **browser**.

### Setup
1. Navigate to the sheet URL
2. Check if there's already a header row. If the sheet is empty, create headers in row 1:

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| Название позиции | Компания | Грейд | Индустрия | Страна/город | Ссылка | В чем основной смысл вакансии? Для решения какой задачи компания ищет человека? |

3. Find the first empty row after the headers (or row 1 if the sheet is empty)

### Data entry
For each vacancy, click the appropriate cell and type the extracted data. Move through columns A→G for each row. After completing a row, proceed to the next vacancy.

If the sheet already has some data, append new rows after existing ones — don't overwrite.

### Handling sheet errors
- If the browser can't open the sheet (permission error), ask the user to check that "Anyone with the link can edit" is enabled in sharing settings
- If a cell formula is already there, click into the cell carefully before typing to avoid breaking the sheet

---

## Phase 4: Summary

After filling the sheet, report back to the user:
- How many vacancies were added
- Which job boards you searched
- Any notable patterns (e.g., "Most senior roles require experience with X", "Half the positions are fully remote")
- If any vacancies were skipped and why

Example:
> "Done! I added 12 vacancies to your sheet, sourced from LinkedIn (5), HH.ru (4), and Glassdoor (3). Most listings for Senior iOS engineers in Germany require German language skills or offer fully remote options. 2 LinkedIn postings were skipped — one was a duplicate and one was marked 'Easy Apply only' without a detailed description."

---

## Important Notes

- **Be honest about data quality.** If a job posting lacks an industry or grade specification, say so (e.g., write "не указано" or make a reasonable inference and note it's inferred)
- **Don't rush.** It's better to have 10 well-analyzed vacancies than 20 superficial ones
- **The "смысл вакансии" column is the most valuable.** Invest time here — this is what helps the user decide whether to apply. Avoid generic filler like "работа в команде" — focus on the actual business context
- **Keep the Google Sheet open** in the browser tab while writing, and take a screenshot at the end to confirm the data looks correct before reporting completion
