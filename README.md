# Job Application Studio

A local browser app that compares job descriptions with your experience and drafts editable, evidence-based application notes for your review. It does not automate LinkedIn or submit applications.

## Use

Open `index.html` in a browser, add the job title, company, and job description, then choose **Analyze fit and draft**. Edit the generated text and submit the application yourself on the employer or LinkedIn page. Choose **Save to tracker** to keep the role in the application tracker.

The page runs without a server or API key. It does not sign in to LinkedIn, collect job listings, or submit applications. The fit score is a lightweight keyword estimate and should be checked against the full role requirements.

## Application tracker

Saved roles, match scores, status, and notes are stored in the browser's local storage for this site. The pasted job description and generated draft are not saved. Tracker entries stay on that browser and device, and may be removed if browser storage is cleared.

## Live dashboard

The `Deploy dashboard to GitHub Pages` workflow publishes `index.html` after changes reach `main`. The live site URL is [Job Application Studio](https://Prateekgupta-08.github.io/Job-Application-Studio/).

For the first deployment, set the repository's **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. After merging this workflow to `main`, check the Actions tab for the deployment result.

## Current resume profile

The prototype uses experience and outcomes from the supplied resume, including 8+ years across B2B SaaS, FinTech, and cybersecurity; ABM and ICP research; competitive intelligence; Salesforce and HubSpot; Power BI, Tableau, SQL, and Excel; and quantified lead quality, SDR meeting, CRM accuracy, and pipeline outcomes. Personal contact details are not included in the page.

## Current limitations

- Job descriptions are pasted by the user; LinkedIn is not accessed.
- Matching uses a small set of resume terms and phrase checks, so synonyms can be missed.
- Drafts are templates assembled from resume evidence, not an AI-generated cover letter.
- No jobs or drafts are saved after the tab is closed.
