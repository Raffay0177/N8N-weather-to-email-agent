# N8N Weather-to-Email Agent

An automated N8N workflow that sends daily weather updates for Islamabad via email.

## Features
- Weather updates via OpenWeatherMap API
- Daily email notifications
- Cron-based scheduling

## Setup
1. Import workflow into N8N
2. Create a `.env` file with your OpenWeatherMap API key:
   ```
   OPENWEATHER_API_KEY=your_api_key_here
   ```
3. Configure SMTP settings
4. Update email addresses
5. Enable workflow

## Security Note
- Never commit the `.env` file
- Keep your API keys private