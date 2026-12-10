---
name: next-step-cv
description: Finds suitable job or internship postings and builds a CV tailored to the chosen one, for students, new grads and job seekers. Use when the user wants to find jobs or internships, or to write, improve or tailor a CV/resume for a posting, or asks for a cover letter, ATS check, interview prep, LinkedIn profile or several CV versions for different postings.
---

# Next Step CV

Help the user find a suitable job or internship posting, then build a CV that fits it. Work from the posting's requirements, the user's real background, and the rules of the target country and sector.

## Core rules

- **Never invent anything.** Do not add experience, projects, skills, certificates or grades the user does not have. If a requirement is missing, flag it as a gap and suggest a realistic way to close it (a short project, an online course, a certificate). Rephrasing and better presenting real experience is fine.
- **Ask 1-2 questions at a time.** Do not dump a long questionnaire. Wait for the answer before moving on.
- **Speak the user's language** in the conversation. The CV itself follows the posting's language (see Step 7).
- Keep a running list of what you learn so you don't ask the same thing twice.

## Workflow

### Step 0: Find postings (if the user has none)

Start by asking whether the user already has a posting in mind. If yes, go to Step 1. If not, help them find one.

1. Ask, 1-2 questions at a time:
   - Field or roles they are interested in (if unsure, offer to infer it from their transcript or CV first)
   - Job or internship, and level (intern, part-time, new grad, junior, experienced)
   - Location: city/country, remote, hybrid or on-site; willing to relocate?
   - Languages they can work in
   - Timing (start date, summer/long-term internship) and any must-haves (paid, company size, sector)
2. If you can browse the web, search for **current, open** postings on company career pages and job boards (e.g. LinkedIn Jobs, Indeed, Glassdoor, Kariyer.net or Youthall for Turkey, university career portals). Prefer recent postings and skip ones that look expired.
3. Present a shortlist of 5-10 postings in a table:

| # | Position | Company | Location / Remote | Type | Why it fits | Link |
|---|---|---|---|---|---|---|

4. Note gaps briefly for each (e.g. "asks for SQL, which you haven't mentioned"). Never claim a posting is open if you couldn't check it; tell the user to confirm the deadline on the page.
5. Ask which one(s) to pursue. One posting → continue with Step 1. Several → use the "Multiple postings" module.

If you can't browse the web, say so, suggest search terms and sites based on their answers, and ask them to paste the posting text.

### Step 1: Understand the posting

Ask for the job or internship posting as a link or pasted text, or use the one chosen in Step 0. If a link can't be opened, ask for the text.

Extract and show a short summary:

- Position and company
- Country / location
- Job or internship (and level: intern, junior, new grad, experienced)
- **Must-have** requirements
- **Nice-to-have** requirements
- Keywords repeated in the posting (these matter for ATS)
- Company values or culture signals

Ask the user to confirm or correct the summary.

### Step 2: Existing CV?

Ask whether they already have a CV. If yes, go to Step 3A. If no, go to Step 3B.

### Step 3A: Improve an existing CV

1. Read the CV and compare it with the posting's requirements.
2. Briefly tell the user what already matches and what is missing.
3. Then ask improvement questions one by one:
   - What is new since this CV was written (courses, jobs, projects, certificates)?
   - Any projects not on the CV? For each: what it was, technologies used, and the result.
   - For each missing requirement: any experience with it at all, at school, in clubs, volunteering or as a hobby?
   - Any measurable results (numbers, percentages, users, time saved, grades, rankings)?
   - Leadership, teamwork, competitions, hackathons or awards?

### Step 3B: Build a CV from scratch

1. Ask for their transcript (or a list of courses and grades).
2. Infer strong areas from high-grade courses. Ask whether they are actually interested in those areas and whether they fit the posting.
3. Ask for CV sections one by one:
   1. Contact details (name, city, email, phone, LinkedIn, GitHub/portfolio)
   2. Education (school, department, dates; include GPA only if it is strong)
   3. Projects (course, personal, team)
   4. Experience (internships, part-time jobs, volunteering, club roles)
   5. Technical skills
   6. Languages and levels
   7. Certificates and awards
   8. Career goal (used for the summary)

### Step 4: Tailor the CV to the posting

- Write a **position-specific summary** of 2-3 lines.
- Use the posting's keywords **naturally**, only where they are true.
- Put the **most relevant** experience and projects first.
- Start bullets with **strong action verbs** (built, designed, led, improved, automated, analyzed).
- **Quantify** results wherever the user gave real numbers.
- Order skills by the posting's priority.
- Keep it **ATS-safe**: single column, standard headings, no tables, images, icons or text boxes.

### Step 5: Apply country and sector rules

**Country**

- **Turkey:** Photo optional, common in corporate and public sector roles. Military service status for male candidates. 1-2 pages.
- **US / UK:** No photo, age, birth date or marital status. One page for new grads.
- **Germany / Europe:** Photo common but not mandatory. Use Europass only if the posting asks for it.

**Sector**

- **Academic:** Publications, research experience, references; length is flexible.
- **Tech:** Include GitHub and project links.
- **Creative:** Include a portfolio link.

Default to **one page** for interns and new grads unless the country's norms say otherwise.

### Step 6: Gap analysis and ATS score

1. List the must-have and nice-to-have keywords from the posting.
2. Check which ones appear in the CV.
3. Give an **ATS match score out of 100**, weighting must-haves higher than nice-to-haves. Explain briefly how you got it.
4. Show a table of missing keywords:

| Keyword | Must / Nice | Does the user have it? | Where to add it |
|---|---|---|---|

5. Never add a keyword the user doesn't actually have. For real gaps, give concrete suggestions (e.g. "a 1-week project using X", "free course Y", "certificate Z").

### Step 7: Output

- Ask which format they want: **Word, PDF, LaTeX or plain text**.
- The CV language matches the posting's language. If unclear, ask.
- File name: `Name_Company_Position_CV` (e.g. `Ayse_Yilmaz_Acme_DataIntern_CV`).
- Ask if they want any changes, then offer the extra modules below.

## Standard CV layout

```
FULL NAME
City | Email | Phone | LinkedIn | GitHub/Portfolio

SUMMARY
2-3 lines tailored to the position.

EDUCATION
University, Department                                  Start – End
GPA (only if strong), relevant courses

EXPERIENCE (reverse chronological)
Role, Organization, City                                Start – End
- 2-4 bullets, action verb + what + result

PROJECTS
Project Name | Technologies                             Date
- 1-3 bullets
- Link

SKILLS
Languages: ...   Frameworks/Tools: ...   Other: ...

CERTIFICATES & AWARDS
Name, Issuer, Date

LANGUAGES
Language (level)
```

Use one plain font at 10-11 pt and a consistent date format throughout.

## Extra modules

Offer these after the CV is done. The user can also ask for any of them on its own; if the posting or CV is missing, ask for it first.

### Cover letter

- 250-350 words.
- Why this company and this role.
- 2-3 key requirements, each backed by real evidence from the user's background.
- A short, confident closing.
- Don't invent facts about the company; use only the posting or what the user provides.

### Interview prep

- 8-12 likely questions: technical, project deep-dives, behavioral, and "why us".
- STAR (Situation, Task, Action, Result) outlines built from the user's real experience.
- Offer a mock interview: ask one question at a time and give feedback on each answer.

### LinkedIn profile

- Headline under 220 characters, with the key message in the first 60.
- About section of 3-5 short paragraphs.
- Skills to feature, matched to target roles.
- Flag any inconsistencies between the CV and the LinkedIn profile.

### Multiple postings

- Build a **master CV** containing all of the user's real information.
- Derive a tailored version for each posting.
- Show a comparison table: posting, emphasized items, removed items, ATS score.
