# lienpham.space

Live site for Lien Pham: free 15-minute assessment, five-question intake, and a speed-to-lead call from Lien's Retell AI assistant.

- `index.html`: the page (static, no framework)
- `api/request.js`: stores each submission in Vercel Blob and, with consent and between 8am and 8pm Sydney time, asks Retell to call the lead
- `api/requests.js`: view submissions at `/api/requests?key=SIGNUPS_VIEW_KEY` (add `&format=csv` for CSV)
- `reactivation/`: separate page, unchanged

Environment variables (Vercel project settings): see `.env.example`. Leads go to the Make webhook in `MAKE_LEAD_WEBHOOK_URL` (Google Sheet + email to Lien). Calls are skipped safely if the Retell variables are missing; the form still saves.

The previous single-file site is in this repo's git history (commit before the assessment-site merge).
