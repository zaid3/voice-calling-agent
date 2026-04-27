# 📞 Voice Calling AI Agent

> **An open-source AI voice agent that handles inbound customer calls and outbound store calls — powered by Claude AI and Vapi.ai**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Built with Claude](https://img.shields.io/badge/AI-Claude%20by%20Anthropic-blue)](https://anthropic.com)
[![Powered by Vapi](https://img.shields.io/badge/Voice-Vapi.ai-purple)](https://vapi.ai)
[![Part of LocalPulse](https://img.shields.io/badge/Part%20of-LocalPulse%20AI-orange)](https://github.com/zaid3/local-ai-commerce)

---

## 🤔 Why I Built This

Text is great. But some people just want to call.

An elderly shop owner in North London shouldn't have to learn WhatsApp formatting to renew their offer. A customer walking down the high street shouldn't need an app to ask "what pizza deals are near me right now?"

Voice is the most natural interface we have. So I built two AI agents — one that listens, and one that calls — to make the LocalPulse platform work for everyone, not just the tech-savvy.

---

## 🎯 Two Agents in One

### Agent 1 — Inbound Customer Agent
Customers call a phone number and ask about nearby offers in plain English.

```
Customer: "Hi, are there any food deals near Oxford Street?"
Agent:    "Yes! I can see three active offers near you right now.
           Romano's Pizza has 25% off all pizzas until 9pm tonight.
           The Corner Deli on Oxford Street has a meal deal for £5.
           And Pret a Manger nearby has free coffee with any sandwich.
           Would you like directions to any of these?"
```

### Agent 2 — Outbound Store Agent
The system automatically calls store owners before their offers expire.

```
Agent:  "Hi, this is LocalPulse. Your pizza offer expires in 2 hours.
         Would you like to renew it for another 24 hours?
         Press 1 to renew, or press 2 to let it expire."
Store:  *presses 1*
Agent:  "Perfect! Your offer has been renewed until tomorrow at 9pm.
         Have a great evening!"
```

---

## 🔄 System Architecture

```
INBOUND FLOW
Customer dials number (Twilio)
        ↓
Vapi.ai answers the call
        ↓
Claude AI understands the request
        ↓
Queries Supabase for nearby offers (PostGIS)
        ↓
Claude AI formulates natural response
        ↓
Vapi.ai speaks the response
        ↓
Conversation continues until resolved

OUTBOUND FLOW
n8n detects offer expiring in 2 hours
        ↓
Triggers outbound call via Vapi.ai
        ↓
Vapi.ai calls the store owner's number
        ↓
Claude AI conducts the renewal conversation
        ↓
Outcome (renew/expire) saved to Supabase
        ↓
Map updates automatically
```

---

## ✨ Agent Capabilities

### Inbound (Customer)
- 🗣️ **Natural conversation** — understands casual, unscripted questions
- 📍 **Location-aware** — finds offers near a postcode or area name
- 🔍 **Category search** — "any coffee deals?" or "cheap lunch near me?"
- ⏰ **Real-time data** — only reads currently active, unexpired offers
- 🔄 **Follow-up questions** — handles multi-turn conversation naturally
- 📞 **Call transfer** — can connect caller directly to the store

### Outbound (Store)
- 📲 **Automated renewal calls** — triggered 2 hours before expiry
- 🔘 **Simple keypress responses** — no complex voice input required
- 📊 **Outcome tracking** — logs every call result to the database
- 🔁 **Retry logic** — calls back once if no answer
- 🌐 **Multi-language ready** — architecture supports language switching

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Voice Platform | Vapi.ai | Call handling, STT, TTS |
| Phone Numbers | Twilio | Inbound/outbound calling |
| AI Brain | Claude (Anthropic) | Conversation & reasoning |
| Database | Supabase + PostGIS | Offer data + geolocation |
| Workflow | n8n | Trigger outbound calls |
| Hosting | Coolify (self-hosted VPS) | Infrastructure |

---

## 🚀 Setup

### Prerequisites
- Vapi.ai account with API key
- Twilio account with a phone number
- Anthropic API key
- Supabase project with offers data

### 1. Clone the repo

```bash
git clone https://github.com/zaid3/voice-calling-agent
cd voice-calling-agent
npm install
```

### 2. Set environment variables

```bash
cp .env.example .env
```

```env
ANTHROPIC_API_KEY=your_anthropic_key
VAPI_API_KEY=your_vapi_key
VAPI_PHONE_NUMBER_ID=your_vapi_number_id
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_service_key
```

### 3. Configure the Inbound Agent in Vapi

Create a new assistant in Vapi dashboard with:

```json
{
  "name": "LocalPulse Customer Agent",
  "model": {
    "provider": "anthropic",
    "model": "claude-sonnet-4-20250514",
    "systemPrompt": "You are a helpful LocalPulse assistant. Your job is to help customers find nearby offers and deals. You have access to real-time offer data. Be friendly, concise, and helpful. If you don't know the exact location, ask for their postcode or nearest landmark."
  },
  "voice": {
    "provider": "11labs",
    "voiceId": "rachel"
  },
  "functions": [
    {
      "name": "getNearbyOffers",
      "description": "Get active offers near a location",
      "parameters": {
        "location": "string",
        "category": "string (optional)",
        "radius_metres": "number (default 1000)"
      }
    }
  ]
}
```

### 4. Set up Outbound Call Trigger in n8n

Import `n8n/outbound-caller.json` into your n8n instance. This workflow:
- Runs every hour
- Finds offers expiring within 2 hours
- Triggers Vapi outbound call to each store owner
- Updates Supabase with call outcome

### 5. Run the server

```bash
npm start
```

---

## 📁 Project Structure

```
voice-calling-agent/
├── src/
│   ├── agents/
│   │   ├── inbound-agent.js     # Customer call handler
│   │   └── outbound-agent.js    # Store renewal call handler
│   ├── functions/
│   │   ├── get-nearby-offers.js # PostGIS geospatial query
│   │   ├── renew-offer.js       # Handle renewal confirmation
│   │   └── transfer-call.js     # Connect caller to store
│   ├── vapi/
│   │   ├── client.js            # Vapi API wrapper
│   │   └── webhooks.js          # Handle Vapi call events
│   └── db/
│       └── supabase.js          # Database operations
├── n8n/
│   └── outbound-caller.json     # n8n workflow export
├── .env.example
└── README.md
```

---

## 💬 Sample Conversations

### Customer asking about food deals

```
Agent:    "Hi, welcome to LocalPulse! What can I help you find today?"
Customer: "Yeah hi, I'm looking for somewhere cheap to eat near Brixton"
Agent:    "Sure! I've got 4 food offers active in Brixton right now.
           The best one is Nana's Kitchen on Coldharbour Lane —
           they're doing jerk chicken rice for £6 until 8pm.
           There's also a pizza deal at Franco's, two for one until 6.
           Would either of those work for you?"
Customer: "How far is Nana's Kitchen?"
Agent:    "About a 4 minute walk from Brixton tube station,
           on Coldharbour Lane near the market. 
           Want me to give you the exact address?"
```

### Store renewal call

```
Agent:    "Hello, this is an automated message from LocalPulse.
           Your offer — 20% off all cakes — expires in 2 hours.
           Press 1 to renew it for another 24 hours.
           Press 2 to let it expire."
Owner:    *presses 1*
Agent:    "Done! Your offer has been renewed until tomorrow at 5pm.
           Thanks for being part of LocalPulse. Goodbye!"
```

---

## 🗺️ Roadmap

- [x] Inbound customer call agent
- [x] Outbound store renewal agent
- [x] PostGIS geospatial offer queries
- [x] n8n trigger workflow
- [ ] SMS fallback if call fails
- [ ] Voice offer submission (call in your offer instead of WhatsApp)
- [ ] Arabic and Urdu language support
- [ ] Call analytics dashboard
- [ ] Sentiment analysis on customer calls

---

## 🤝 Part of the LocalPulse AI Platform

This is one component of [LocalPulse AI](https://github.com/zaid3/local-ai-commerce) — an open-source hyperlocal commerce platform for UK small businesses.

Other components:
- 🗺️ [local-ai-commerce](https://github.com/zaid3/local-ai-commerce) — Main platform & live map
- 📱 [whatsapp-ai-agent](https://github.com/zaid3/whatsapp-ai-agent) — WhatsApp offer submission
- 🗺️ [hyperlocal-map-api](https://github.com/zaid3/hyperlocal-map-api) — Geospatial API

---

## 👤 Author

**A Haque**
- AI/ML Engineer | MSc Data Science
- Member, Royal Statistical Society
- 🐙 GitHub: [@zaid3](https://github.com/zaid3)
- 📧 Email: [ahaque@atomicmail.io](mailto:ahaque@atomicmail.io)
- ✍️ Writing: [hackernoon.com/u/ahaque](https://hackernoon.com/u/ahaque)

---

## 📄 Licence

MIT — free to use, modify, and deploy.
