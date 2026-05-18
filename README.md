# Automated Job Screening Agent

An automated pipeline that fetches Gmail job alerts, evaluates them using Gemini AI based on a custom candidate profile, and syncs high-quality matches to a Notion database.

## Features
* **Gmail Automation**: Extracts and cleans job alert emails from a specified Gmail label.
* **AI Evaluation**: Uses Gemini to score jobs (0-12) against custom criteria.
* **Notion Sync**: Logs qualified jobs to Notion with structured insights (Score, Recommendation, Why Fit, Risk Flags).
* **Smart Filtering**: Drops low-quality matches (Score < 3) and prevents duplicate URLs via the Notion API.
* **Privacy-First Design**: Reads candidate profile details from a local text file to prevent PII leaks in the codebase.

## Tech Stack
* **Language**: Python
* **APIs**: Google Gmail API, Google Generative AI (Gemini), Notion API
* **Libraries**: google-api-python-client, google-generativeai, notion-client, beautifulsoup4, python-dotenv

## Setup & Configuration

Follow these steps to configure the project locally:

1. Install dependencies:
   run `pip install -r requirements.txt`

2. Environment Variables:
   Create a `.env` file in the root directory with the following content:
   GEMINI_API_KEY=your_gemini_api_key
   NOTION_TOKEN=your_notion_integration_token
   NOTION_DATABASE_ID=your_notion_database_id

3. Gmail Credentials:
   Place your Google OAuth client credentials file at `utils/credentials.json`.

4. Candidate Profile (Important):
   Create a `profile.txt` file in the root directory to store your background and preferences (Do NOT commit this to GitHub):
   - Location: Toronto, ON (Strict preference for local or hybrid/remote roles).
   - Role: Data Scientist 
   - Strengths: Python, SQL, Pandas, PySpark, data pipelines...
   - Preferences: ...

5. Run the script:
   run `python main.py`
