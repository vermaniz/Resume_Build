# How to tailor this resume to a job description (JD)

Use this every time you apply for a role. It takes about 15 minutes per JD.
The resume is the single file `index.html`. The layout, font and theme never change. Only the words change.

---

## 1. The rules (read once)

1. **Never claim something you have not done.** Recruiters and interviewers test every line. If a JD asks for a skill you don't have, leave it out. Do not guess numbers.
2. **One A4 page.** The page is nearly full (about 721pt of 729pt). Every added line needs a removed line.
3. **Change only these places:** Summary, Projects (which 3, and their order), Experience (order and a few words), Skills (order), Tools (order), Certifications (order).
4. **Never change:** the header, your name, employer, job title, dates, the numbers in Experience, Education, and the design.
5. **Use the JD's exact words** where they are true. An ATS matches words, so write "Stakeholder Management", not "working with people".
6. **Do not upload tailored copies to the public GitHub repo.** Keep them on your computer and send the PDF. The public site should hold your general resume.

---

## 2. Step by step

**Step 1 – Decide whether the JD is worth it (2 minutes).**
Check the years of experience and any "must have". If it asks for 5+ years of product experience, or a domain you have not worked in (capital markets, finance for AI, WhatsApp APIs), skip it. A better wording will not beat that filter.

**Step 2 – Pull out the keywords (5 minutes).**
Copy the "Responsibilities" and "Must have" lists. Underline repeated nouns and verbs. Sort them into:

| Group | Examples |
|---|---|
| Product skills | PRD, roadmap, backlog, user stories, acceptance criteria, KPIs, prioritisation, discovery |
| Working with people | stakeholders, cross-functional, engineering, Scrum ceremonies |
| Data and tools | SQL, Jira, Azure DevOps, Confluence, Figma, Power BI, analytics tools |
| Domain | AI / GenAI, enterprise, marketplace, HR, fintech |

**Step 3 – Check each keyword against the truth list (3 minutes).** See section 5. If it is true, it can go on the resume. If not, skip it.

**Step 4 – Make the edits (5 minutes).** See section 3.

**Step 5 – Check the fit and export (2 minutes).** See section 6.

---

## 3. What will usually change, and what stays

| Section | What you change | What stays |
|---|---|---|
| **Summary** | The headline (first sentence) and the last sentence (the roles you are seeking). Keep it to 3 lines. | "Release Manager", "over 4 years at Deloitte", the portfolio mention. |
| **Projects** | Which 3 of your 9 case studies to show, and their order. Put the closest match to the JD first. | The honest wording: "prototype", "targeting", "goals". Never write "delivered" for a target. |
| **Experience** | The bullet order (put the most JD-relevant first) and a few words, for example "stakeholders" or "requirements". | Employer, title, dates and every number. |
| **Skills (Product Management line)** | The order of the items, so the JD's top skills come first. Add a keyword only if it is true. | The items you have confirmed. |
| **Tools** | The order, so the JD's tools come first. | Only tools you actually use. |
| **Certifications** | The order. | The four you hold. |
| **Education, Accomplishments, header** | Nothing. | Everything. |

---

## 4. Worked examples (from the JDs you collected)

| JD | Fit | Emphasise |
|---|---|---|
| **Physics Wallah – AI Product Associate** | Strong | Summary headline "AI product". Lead Projects with NotebookLM (live Lovable prototype) and Quora. Skills: AI / GenAI Products first. Tools: Lovable first. Certifications: AI Product Management, Claude. |
| **EY – Product Analyst / Owner** | Strong | Stakeholder Management, Agile / Scrum, requirements and acceptance criteria. Tools: Azure DevOps and SQL first, then Confluence, Figma. Experience: lead with the requirements bullet and the release-management bullet. Certifications: Business Analyst first. |
| **Zeko – Associate Product Manager** | Possible | Product thinking, working with engineering, planning. Lead with Projects. Note: a junior role, so check the pay. |
| **isolved – APM, Partner Integrations** | Partial (asks for 6+ years, REST APIs, data mapping) | Pipelines, Dynamics CRM and cross-org work in Experience. LinkedIn project (architecture, events). Only apply if you can speak to APIs honestly. |
| **OLX – Product Manager (B2C marketplace)** | Partial | Quora and Uber cases (marketplace). No consumer-marketplace work experience, so expect to be filtered. |
| **ABM, KPMG, Just Dial** | Weak | They need capital markets, finance plus AI product experience, or WhatsApp API experience. Skip unless you have it. |

---

## 5. Truth list (what you can and cannot claim)

**Confirmed true (use freely):**
Agile / Scrum, release governance (approvals, calendar, rollback plans), Figma, Notion, Azure DevOps, Jira, Confluence, SQL, Lovable, Salesforce. All Experience numbers. PRDs with acceptance criteria. RICE prioritisation. User research (surveys, interviews, teardown). The AI Product Management, Claude, Agentforce and Business Analyst certifications.

**Not confirmed (do not add until true):**
User stories as a written deliverable, a real work backlog, UAT, sprint ceremonies you ran, REST APIs / Postman, Power BI or other analytics tools (Mixpanel, GA, Amplitude), A/B tests you actually ran, CSPO / PSPO, data mapping.

**Project facts are targets, not results.** Retention targets (+5–10% in 6 months) and the LinkedIn goals (300 ms, 99.95%) are design goals. Keep the words "targeting" and "goals".

If you do the work later (for example write user stories on a real project), tell Claude and it can be added.

---

## 6. Where things live in `index.html`

Search the file for these comments (`Ctrl+F`):

| Comment | Section |
|---|---|
| `<!-- Summary -->` | Summary paragraph |
| `<!-- Projects -->` | The three project bullets |
| `<!-- Experience -->` | Deloitte USI bullets |
| `<!-- Skills -->` | Product Management line and Tools line |
| `<!-- Certifications -->` | Certifications line |
| `<!-- Education -->` | Education |
| `<!-- Accomplishments -->` | Accomplishments |

Bold text uses `<strong>…</strong>`. Write `&amp;` for "&" and `&ndash;` for "–". See `README.md` for how to edit, upload and download the PDF.

**Fit check before you export:**
- Open the page in Chrome and print preview. It must show **1 page**, A4, Margins "Default".
- Targets: Summary 3 lines, Product Management skills 2 lines, Projects 3 lines each, Experience bullets 1–2 lines each.
- If it spills to page 2, shorten the longest bullet first. Do not shrink the font.

**File name for the PDF:** `Manish_Verma_Resume_<Company>.pdf`.

---

## 7. A prompt you can paste into Claude

```
Tailor my resume (index.html) to this JD. Rules:
- Change only the Summary, the order of Projects, the order and a few words of Experience bullets,
  and the order of Skills, Tools and Certifications.
- Use only things in my "truth list" (TAILORING.md section 5). Do not invent skills, tools or numbers.
- Keep it to one A4 page and do not change the layout.
- Work on a copy named resume-<company>.html, not on index.html.
- Tell me which keywords from the JD you could not use because they are not true for me.

JD:
<paste the JD here>
```

---

## 8. Before you press Apply

- [ ] The role fits your years of experience and domain.
- [ ] The resume is one page and the PDF text is selectable (try copying a line).
- [ ] Your LinkedIn headline and About section say the same thing as the Summary.
- [ ] The portfolio link opens and the case studies you list are visible.
- [ ] You can answer these for every bullet: who used it, what changed, what number, and how you measured it.
- [ ] If you can, ask someone at the company for a referral. It beats an ATS application for a career switcher.
