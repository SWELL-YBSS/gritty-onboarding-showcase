# Gritty Contracting — New Starter Onboarding Form (Portfolio Demo)

A standalone, submission-disabled copy of a real client build — a 5-step onboarding wizard for new Gritty Contracting starters, with conditional validation, signature capture, and a downloadable PDF summary.

This is a snapshot for portfolio purposes, not a maintained fork of the live client project.

## What's different from the real build

- **Submission is permanently disabled.** The real form is wired to post to a Power Automate webhook once the client sets one up; this demo never does — hitting Submit just logs the payload to the browser console and shows the success screen. A yellow ribbon at the top makes this obvious.
- **Two steps were removed entirely**, since they touch money or third-party confidential documents that don't belong in a demo shown to an unrelated business owner:
  - *Additional superannuation contribution* — collected salary deduction amounts/percentages and a signature authorising a payroll deduction.
  - *Policy documents* — required opening and acknowledging Gritty's actual internal Employee Handbook, Position Description, and Tradesman Leveling System (which includes real wage-tier figures).
- Everything else is untouched: Personal details, Emergency contact, Pre-employment health declaration (conditional Yes/No questions, matrix checklists, signature), Motor vehicle driver declaration (licence details, driving history, signature), and Review & submit.

## Files

- `index.html` — the whole app (structure, styling, and logic in one file)

No `netlify/functions/` or `netlify.toml` in this repo — the demo has nothing to call.

## Try it

Open `index.html` and go through the wizard. Try `?preview=success` on the URL to jump straight to the success screen.

## Hosting

Deploy the same way as any static site: drag `index.html` into Netlify Drop (or any static host). No environment variables, no serverless function, nothing to configure.
