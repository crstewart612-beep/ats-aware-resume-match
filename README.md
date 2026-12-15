# Resume Match (ATS-Aware Resume Match)

Resume Match tells a job seeker how their resume will score in the applicant tracking system (ATS) a specific employer uses, before they apply.

The user picks the employer's ATS, pastes the job description and uploads their resume. The app returns a score, a report of which requirements the resume meets and misses, and a guided rewrite. After the rewrite, it scores the new version so the user can see the change.

**Live app:** https://ats-aware-resume-match.lovable.app

## What it does

- **Scores against 17 ATS platforms**, each with its own scoring scale and parsing rules: Workday Recruiting, Oracle Taleo, SAP SuccessFactors, iCIMS, Oracle Recruiting Cloud, Greenhouse, Lever, SmartRecruiters, Jobvite, Ashby, BambooHR, Workable, JazzHR, Breezy HR, Zoho Recruit, Bullhorn and Avature. A "Not sure" option applies universal rules.
- **Shows a met / missed report** for each requirement in the job description.
- **Guided rewrite:** asks the user clarifying questions first, so the rewrite uses real experience instead of invented claims.
- **Before-and-after score** so the user can decide if the job is worth applying for.
- **Free quick score** worked out in the browser by matching the job description's most repeated terms to the resume. No AI call, so free use costs nothing to run.
- **Reads PDF and Word resumes** and exports the rewrite as a Word (.docx) file.

## How it works

| Piece | Where |
| --- | --- |
| Free keyword score (runs in the browser) | `src/lib/quick-score.ts` |
| AI scoring and rewrite (Google Gemini, server only) | `src/lib/resume-ai.server.ts`, reached through `/api/analyze` and `/api/rewrite` |
| Output schemas shared by server and UI (zod) | `src/lib/resume-schemas.ts` |
| ATS rules and scoring scales | `src/data/ats.ts`, `src/lib/ats-rules.server.ts` |
| Paid access codes, enforced server-side | `src/lib/access.server.ts` |

AI results stream to the browser as partial objects, so long reports appear as they are written instead of timing out.

## Privacy

There are no accounts and no stored resumes. Resumes and reports live only in the browser page while it is open. Paid access uses a one-time code instead of a login.

## Tech stack

TypeScript, React, TanStack Start and Router, Tailwind CSS, Supabase, Vercel AI SDK with Google Gemini, Paddle payments, hosted on Netlify. PDFs are read with pdfjs-dist, Word files with mammoth, and Word exports are built with docx.

## Testing

Automated tests run with Vitest and cover the quick score, resume rules, report output, access codes and app routing.

```bash
npm install
npm test        # run the test suite
npm run dev     # start the app locally
```

The AI and payment features need these environment variables (not stored in this repo): `GEMINI_API_KEY` and the Paddle API keys and price IDs.

## Author

Built by Charlene Stewart, business systems analyst. [LinkedIn](https://www.linkedin.com/in/charlene-stewart-5a953b20/)
