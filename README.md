# CV & Cover Letter Studio

A one-page web app that runs as a **Claude artifact** on claude.ai. You save your career facts once, paste a job post, and Claude writes a CV and cover letter tailored to that job, as real Word (.docx) files.

The app ships with **no personal data**. Each person fills in their own facts.

## What it does

- **Tailors from your facts only.** Claude rewords and reorders what you entered but is told never to invent employers, dates, numbers, tools or degrees.
- **CV (A4, Word):** name and headline, tagline, contact line, About me, Work experience (newest first; promotions at one employer shown as separate dated titles), Education, Certificates, Side projects (heading is your choice), Skills & tools, Languages. Single column with no tables, so applicant tracking systems can read it.
- **Cover letter (A4, Word, German business-letter layout / DIN 5008):** your name, the company's address block (taken from the ad), place and date on the right, a bold subject line with the job title and reference number, a greeting by name when the ad names someone, the body (260–340 words, fits one page), "Best regards,", your name, your sign-off line and "Enclosure: CV".
- **Applications list:** every generated application is saved with a status (Applied, 1st Interview, Interview Loops, Rejected, No Offer) and can be reopened, rewritten or downloaded again.
- **Optional Google connections:** saves both Word files into a Google Drive folder you choose and adds a row to a Google Sheet you choose.
- **Arrange layout:** drag the page's blocks into the order you like.

## What you need

- A **claude.ai** account that can publish artifacts. The app uses Claude to write, so it only works inside claude.ai, **not** on GitHub Pages or as a plain file in a browser.
- *(Optional)* The **Google Drive** and **Google Sheets** connectors, connected in claude.ai Settings → Connectors.

## Set it up (about 5 minutes)

1. **Download `index.html`** from this repository (open the file, then click the download button).
2. **Open a new chat on claude.ai**, attach `index.html` and send:

   > Publish this file as a private artifact for me. It needs exactly the capabilities in this JSON: *(paste the contents of `capabilities.json`)*

   Claude publishes it and gives you a link. The artifact is private to you.
3. **Open the link** and go to **My facts**. Fill in:
   - **Name, Headline** (your job title) **and Tagline** (3–5 focus areas, separated by `|`)
   - **Contact line**, e.g. `Berlin | [LinkedIn](https://linkedin.com/in/you) | you@example.com | +49 …`. Write links as `[text](url)`.
   - **Cover letter sign-off line** (printed under your name at the end of each letter)
   - **About me**
   - **Work experience**: one card per employer. For a promotion, put earlier titles in "Earlier titles at this employer", e.g. `Junior Designer | 03/2019 – 06/2021`. Write each achievement on its own line, optionally starting with a short label such as `Launch: …`.
   - **Education**, **Certificates**, **Side projects** (and the section title you want), **Skills**, **Tools**, **Languages** (ideally with CEFR levels, e.g. `German (B2)`)
   - *(Optional)* postal address, earliest start date, salary expectation (used only when an ad asks for it)

   Press **Save facts**.
4. *(Optional)* Under **My facts → Connections**, paste your **Google Sheet link** and **Google Drive folder link**.
5. Go to **Tailor**, paste a job post (and its link), press **Generate CV & cover letter**, then use the download buttons. The first time, claude.ai asks your permission for Claude, Drive and Sheets: allow them.

## Google Sheet layout

Each new application is appended as a row on the **first tab** of your sheet, in this column order:

| A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|
| Company Name | Job Title | Application Status | Stage | Outreach | Job Post URL | Application Date | Salaries | Notes |

The status starts as `Applied` and the date is the day you generated the documents.

## Privacy

- Your facts and applications are stored in your own artifact's database, readable only by you (`"read": "admin"` in `capabilities.json`). Nothing is stored in this repository.
- If you fork this repository, don't commit your own facts, Sheet link or Drive link into `index.html`. They belong in the app's **My facts** screen.

## Customise

Everything is in one file, `index.html`:
- The writing rules for Claude (including the cover-letter structure) are in the function `buildPrompt`.
- The Word layouts are in `cvBody` (CV) and `letterDocx` (cover letter).
- Colours are CSS variables at the top (`--wc-blue`, `--wc-pink`, …).

## Limits

- It runs only as a claude.ai artifact; it can't run on its own.
- Claude can make mistakes. Read every CV and letter before you send it.
- The cover letter is written in English. Layout and conventions follow common German application practice (A4, DIN 5008 letter structure).

## License

MIT, see [LICENSE](LICENSE).
