# Lead Generation and Cold Email Automation with n8n

**Fully automated end-to-end lead generation and personalized cold outreach workflow using n8n.**

This powerful n8n workflow turns Google Places into a hands-free lead machine:

- Scrapes fresh business leads via Google Places API
- Enriches data (website, phone, rating, reviews, domain)
- Uses AI (GPT-4o-mini) to generate hyper-personalized cold emails
- Automatically finds or guesses missing emails by scraping contact pages
- Saves everything to Google Sheets with full tracking
- Sends personalized emails via Gmail and follow-up SMS via Twilio
- Updates status automatically

All on complete autopilot – no manual work required.

## Features

- **Lead Scraping**: Searches Google Places for targeted business types (e.g., restaurants, clinics, salons)
- **Data Cleaning & Enrichment**: Extracts clean company name, address, phone, website, domain, rating, reviews
- **AI-Personalized Emails**: GPT-4o-mini generates warm, human-like cold emails with personalized compliments and pain points
- **Email Discovery**: Scrapes /contact pages for real emails or generates smart guesses (info@domain.com)
- **Central Dashboard**: All leads, generated emails, and status tracked in Google Sheets
- **Automated Outreach**: Sends emails via Gmail + optional SMS via Twilio
- **Status Tracking**: Automatically marks sent, no email found, etc.


## How to Use

1. **Import the Workflow**
   - Download `Lead Generation.json` from this repo
   - In n8n: Go to Workflows → Import → Upload the JSON file

2. **Set Up Credentials**
   - Google Places API key (HTTP Request node)
   - OpenAI API key (for GPT-4o-mini)
   - Google Sheets OAuth
   - Gmail OAuth
   - Twilio (optional for SMS)
   - Olostep or similar for contact page scraping (if used)

3. **Customize**
   - Update search queries in the "Prepare Queries" code node
   - Adjust AI prompt for your offer
   - Set schedules (scraping on Mon/Wed/Fri, daily email enrichment & sending)

4. **Activate & Run**
   - Turn on the workflow and let it run automatically

> **Warning**: Always comply with anti-spam laws (CAN-SPAM, GDPR, etc.), use verified sending domains, and respect unsubscribe requests.

## Requirements

- Self-hosted or cloud n8n instance (latest version recommended)
- API keys for: Google Places, OpenAI, Gmail, Google Sheets, Twilio (optional)

## Contributing

Feel free to fork, improve, and submit pull requests! Issues and suggestions welcome.

## License

MIT License – free to use, modify, and share.

Built with ❤️ by VexaAI  
Star this repo if it helps fill your pipeline! 

#n8n #Automation #LeadGeneration #ColdEmail #AI #NoCode
