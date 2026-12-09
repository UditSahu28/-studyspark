# StudySpark AI — Starter MVP

## Run locally
1. Extract `StudySpark_AI_MVP.zip`.
2. Open `index.html` in Chrome, Edge, Firefox or a mobile browser.
3. No installation, API key or payment is needed for this prototype.

## Features included
- Responsive student dashboard
- Notes Studio with simple local text extraction
- Save notes in browser localStorage
- Create flashcards manually or from `Term: definition` lines
- Generate 4-option MCQs from `Term: definition` lines (choose 5, 10, 15 or 20; answer checking and score feedback)
- Study task planner with completion tracking
- Local progress counters

## Important limitations
This is a front-end MVP, not a production SaaS yet. The "summary" function is simple text extraction, not a real AI model. Data stays in the current browser/device and can be lost if browser storage is cleared. There are no accounts, cloud sync, subscriptions, server-side AI, PDF upload or multi-user features.

## Suggested low-budget launch stack
- Frontend: this HTML/CSS/JavaScript app
- Hosting: GitHub Pages (free) or Netlify free tier
- Database/auth later: Supabase free tier
- AI later: a model API called from a server-side function; keep API keys secret
- Payments later: a payment provider that supports your business and Indian customers; confirm current fees and eligibility

## Production checklist before charging
1. Add server-side authentication and user-specific data access rules.
2. Move user notes and saved content into a database with backups.
3. Add a server-side AI endpoint, input limits, usage quotas and rate limiting.
4. Add payment checkout and verify subscription status on the server.
5. Add privacy policy, terms, contact/support details, account deletion and data export.
6. Test on Android, iPhone and desktop. Do not promise guaranteed exam results.
7. Avoid uploading copyrighted textbooks or sharing generated answers as official exam material.

## MCQ Generator and flashcard content format
Use one fact per line:
`Mitochondria: organelle that produces most cellular ATP`
`Ribosome: site of protein synthesis`


## MCQ Generator usage
1. Open MCQ Generator in the sidebar.
2. Enter a subject or chapter.
3. Paste at least four lines in `Term: definition` format.
4. Choose the number of questions and generate.
5. Select answers and submit to see your score and correct answers.

The current generator is deterministic template-based practice generation from supplied facts, not AI-created exam questions. Review questions for accuracy before using them for exam preparation.

## My Study Materials (added)
- Students can add PDF files up to 15 MB and save website/YouTube links.
- Materials can be categorized by subject, opened, filtered, and removed.
- PDF file bytes are stored in the browser's IndexedDB; link details are stored in localStorage.
- This is device/browser-local storage only. It is not private cloud storage, does not sync across devices, and does not create student accounts.
- To offer account-based private uploads and cross-device sync, connect a backend such as Supabase Auth + Storage + Database and enforce per-user storage permissions.


## Dashboard Study Materials
The PDF upload, study-link saver, and personal materials library are embedded directly in the main Dashboard. This MVP stores PDFs and link records in the current browser/device only; cloud accounts and cross-device sync are not included.
