# AI Recruiter Pipeline 🚀

![n8n Pipeline Architecture](n8n.png)

An automated, rate-limit-resilient backend pipeline built in n8n that parses extensive developer company repositories, evaluates open positions against target developer roles using the Google Gemini API, intelligently scrapes contact information, and automatically structures the outreach funnel.

## Architecture Overview

The system operates as a recursive state machine designed to process datasets sequentially, ensuring maximum compliance with free-tier API quotas and eliminating manual prospecting:

1. **Trigger:** Receives a webhook payload (Target Job Titles and Applicant Email) via a public web form.
2. **Ingestion:** Fetches directory structures and raw markdown contents from targeted repository endpoints.
3. **Evaluation Loop:** Processes data sequentially (Batch Size: 1) using a custom `Split In Batches` engine to bypass concurrent execution limits.
4. **AI Processing & Evaluation:** 
   * **Gemini AI Matcher:** Evaluates company tech stacks against target roles and extracts the company domain (`company_website`) and any direct contact emails (`markdown_email`) found in the repository.
5. **Waterfall Contact Extraction (Scraping):**
   * **Primary Check:** Verifies if Gemini successfully extracted an email directly from the repository markdown.
   * **Secondary Check (Web Scrape):** If no markdown email exists, an HTTP node dynamically requests the company's landing page (`https://...`), and a native JavaScript Code node runs a Regex pattern to parse the raw HTML and extract public HR/Contact emails.
   * **Fallback Logic:** If both checks fail, it securely passes a fallback placeholder (`needs-email@company_name.com`) to prevent pipeline failure.
6. **AI Content Generation:** 
   * **Gemini Email Drafter:** Generates tailored, context-aware cold outreach pitches based on the matched job and company profile.
7. **Data Persistence & Delivery:** Appends match logs to a Google Sheet and stages personalized communication layers directly into a designated Gmail outbox with the dynamically scraped email in the "To" field.
8. **Throttling:** Implements a 20-second step-delay circuit breaker to guarantee strict adherence to standard 15 RPM (Requests Per Minute) free-tier ceilings.

---

## Setup & Installation

### Prerequisites
* An instance of [n8n](https://n8n.io/) (Cloud or self-hosted)
* Google Cloud Console account with **Gmail API** and **Google Sheets API** enabled
* Google AI Studio Gemini API Key

### Deployment Steps

1. **Import the Workflow:**
   * Download the `workflow.json` file from this repository.
   * Open your n8n canvas, click the menu in the top left, and select **Import from File**.

2. **Configure Google OAuth2 Credentials:**
   * Create an OAuth client ID in your Google Cloud Console.
   * Add the n8n OAuth redirect URL to your authorized redirect URIs.
   * Link your credentials inside both the **Create Gmail Draft** and **Log to Google Sheets** nodes. Ensure you explicitly check the required execution scopes during the authorization challenge.

3. **Configure Environment Variables / API Keys:**
   * Append your Gemini API key as a query parameter (`?key=YOUR_API_KEY`) inside the URL fields of both HTTP Request nodes (**Gemini AI Matcher** and **Gemini Email Drafter**).

4. **Initialize Storage:**
   * Create a new Google Sheet.
   * Setup your columns (e.g., `company_name`, `matched_title`, `company_website`, `extracted_email`, `email_subject`, `email_body`).
   * Enable **Text Wrapping** on the Body column for readable logging.
   * Link the document inside your n8n Google Sheets node by switching the parameter to **Sheet Within Document**.

5. **Configure the Webhook Form:**
   * Ensure your **On Form Submit** node includes required fields for the user's `Target Job Titles` and their `Email Address`.

6. **Go Live:**
   * Toggle the workflow status from **Inactive** to **Active** in the top right corner of your n8n interface.
   * Copy the **Production URL** from the trigger node to share the live form.

---

## Quota & Rate Limit Optimization

This pipeline is optimized out-of-the-box to prevent `429 Too Many Requests` status codes on Google's free-tier limits:
* **Batch Size:** Maintained at `1` to avoid massive parallel arrays spinning up asynchronous threads.
* **Interval Buffering:** Equipped with a 20-second `Wait` node at the tail end of the recursive loop to enforce steady, predictive request spacing.
* **Intelligent Type Casting:** Enforces strict JSON schemas (`responseSchema`) on the Gemini models and utilizes intermediate JS mapping nodes (`Clean AI Output`) to prevent `null` value crashes.
* **Fault Tolerance:** Automated retry policies are enabled on all core AI nodes to handle unexpected transient network drops or high-demand API spikes without breaking runtime states.