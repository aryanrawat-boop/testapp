# AI Upsell Tracker Assistant

This is a Streamlit app for analyzing an Upsell Tracker spreadsheet and answering business questions about product adoption, upsell opportunities, demos, pitched products, client priority, and next best actions.

## What It Does

- Upload an Excel or CSV tracker
- Normalize product and status columns
- Show an executive dashboard
- Answer natural-language questions using tracker data
- Generate rule-based upsell recommendations
- Optionally use the OpenAI API for richer consultant-style responses

## Expected Tracker Columns

The app works best with columns like:

- Client ID
- Client Name
- Overall Status
- WhatsApp Business API
- Niaa
- Zing
- Echo
- Raw Data Nurturing Module
- App Telephony
- Amplify
- Lead Ad Form
- Dynamic Activities
- WhatsApp Flows
- MIO AI Voice
- Hot Opportunities
- Demo Pending Opportunities
- Pitched Opportunities
- Priority Score
- Priority Tier
- Next Best Action

## Run Locally

```powershell
cd outputs\upsell-tracker-assistant
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```

## Optional OpenAI Setup

Set your API key before running:

```powershell
$env:OPENAI_API_KEY="your_api_key_here"
```

Without an API key, the app still answers using deterministic spreadsheet analysis.

