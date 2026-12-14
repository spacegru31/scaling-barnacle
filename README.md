# Plainly

Turns pasted WhatsApp updates and a spreadsheet into a one-page programme update, and lists what the data cannot tell you.

## Folder
- `index.html` the page (safe to restyle)
- `api/report.js` serverless function that calls Gemini (do not edit casually)

## Deploy (about 10 minutes, all free)
1. Get a free API key: https://aistudio.google.com/apikey
2. Create a GitHub repo and upload this folder's contents (`index.html` and the `api` folder at the top level).
3. On vercel.com: Add New > Project > import the repo > before deploying, open Environment Variables and add `GEMINI_API_KEY` = your key.
4. Deploy. Open the URL, tap "Load sample data", then "Create update".
5. If you add the key after deploying, redeploy once.

## Restyling in Google AI Studio
Paste `index.html` and use this prompt:

> Restyle this page to look polished and calm, for a non-technical NGO programme manager. Change ONLY the CSS and the HTML markup structure. Do not change any JavaScript, element ids, the fetch to /api/report, or the SAMPLE and FALLBACK text. Keep the section titled "What this data can't tell you" visually the most prominent part of the report. Keep it responsive and print-friendly.

After pasting the result back, re-test with the sample data.

## Honest limits
- The AI reads text; it can misread messy numbers. The page tells users to check figures.
- Only sample data for an imaginary NGO is used.
