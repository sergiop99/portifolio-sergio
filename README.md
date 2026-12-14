# Sergio Pereyra — Portfolio

Personal portfolio for Sergio Pereyra, a technical delivery leader and hands-on engineer for SaaS, AI and mobile products. Dark-themed, fast, and fully static frontend with a Python backend for the contact form.

## Structure

```
├── index.html          # Main portfolio page
├── styles.css          # All styles
├── llms.txt            # Plain-text summary for AI assistants
├── robots.txt          # Allows search engines and AI crawlers
├── sitemap.xml         # Sitemap for search consoles
├── services/           # One page per service (question-style headings)
├── case-studies/       # One page per case study
└── backend/            # Contact form API
    ├── main.py         # FastAPI app
    ├── requirements.txt
    ├── render.yaml     # Render deploy config
    └── README.md       # Backend-specific docs
```

## Frontend

Built with plain HTML, CSS, and vanilla JavaScript — no build step required.

**Sections:**
- Hero with CTA
- What I Build (service cards)
- Case Studies (problem → solution → result)
- Client testimonials (excerpts from 5-star Upwork and Contra reviews)
- Tech Stack
- Experience
- Contact form

**Run locally:** open `index.html` directly in the browser.

**Deploy:** any static host works — Vercel, Netlify, GitHub Pages.

## Backend

FastAPI server that handles the contact form and sends emails via Resend.

**Stack:** Python · FastAPI · Resend · Uvicorn

**Run locally:**
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

API available at `http://localhost:8000`.

**Environment variables required:**
| Variable | Description |
|---|---|
| `RESEND_API_KEY` | API key from resend.com |
| `RESEND_FROM_EMAIL` | Sender address (default: `onboarding@resend.dev`) |
| `RECIPIENT_EMAIL` | Where contact emails are delivered |

**Deploy:** hosted on [Render](https://render.com) via `backend/render.yaml`. Add the env vars in the Render dashboard after connecting the repository.

## Links

- Live site: [sergiopereyra-dev.vercel.app](https://sergiopereyra-dev.vercel.app)
- GCGI: [galindo-consulting.vercel.app](https://galindo-consulting.vercel.app/)
- The header books a 30-minute scoping call at https://cal.com/sergio-pereyra-fpngvk/30min. The closing CTA uses direct email.
- GCGI team size: 14. Confirmed project range: USD 5,000–40,000.
- First milestone within one week is a target, subject to agreed scope and dependencies.
- For company marketing posts, use https://galindo-consulting.vercel.app/ as the destination; this site remains Sergio’s portfolio.

## Content update

Interviewiz and NextBlock narratives follow Sergio’s supplied case descriptions. NextBlock’s approximate US$250K is processing volume, not revenue. Unscoped reliability and guaranteed timeline claims were removed. The existing FastAPI/Resend contact integration is retained, with browser validation, inline status and a 20-second timeout. No test messages are sent during layout checks.

## November 5 follow-up

The closing section combines Cal.com booking, direct email and the existing contact form under Start a Project. The duplicated CTA section is removed. Sergio confirmed his personal record of 500 delivered projects over 20 years, distinct from GCGI’s company total of more than 4,100. The hero attributes the personal record to Sergio.

## AI and search readability

`index.html` carries JSON-LD structured data (Person, Organization and ProfessionalService) linking Sergio's profiles. `llms.txt` summarizes the site for AI assistants, `robots.txt` lets search engines and AI crawlers (GPTBot, ClaudeBot, Google-Extended, PerplexityBot and others) in, and `sitemap.xml` is ready to submit to Google Search Console and Bing Webmaster Tools. Keep these in step when the page copy changes.
