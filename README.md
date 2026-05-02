# 🌾 Kisan AI — AI-Powered Mandi Price Alerts for Pakistani Farmers

<div align="center">

![Kisan AI](https://img.shields.io/badge/Kisan_AI-Live_on_Google_Cloud-1A6B4A?style=for-the-badge&logo=googlecloud&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-Run_Functions-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Business_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-AI_Analysis-F55036?style=for-the-badge)

**A serverless AI system that scrapes live commodity prices from Pakistani mandi portals, analyzes 7-day price trends using Groq AI, and delivers Urdu WhatsApp alerts to farmers telling them exactly when to sell their crops.**

[Live Dashboard](https://kisan-dashboard-869086628548.asia-south1.run.app) · [Google Skills Profile](https://www.skills.google/public_profiles/4c911159-0d39-47fb-ad05-bd2733d921f5) · [Demo Video](#demo)

</div>

---

## The Problem

Pakistan has over **8 million smallholder farmers** who sell produce through intermediaries (arthis) without any visibility into real mandi prices. This information asymmetry results in:

- Farmers accepting below-market prices due to lack of price data
- Post-harvest losses from delayed selling decisions
- Over-reliance on middlemen who exploit information gaps
- No existing solution works on basic smartphones without internet-savvy users

## The Solution

Kisan AI automates price intelligence and delivers it as a simple WhatsApp message. The farmer does not need to open any app or visit any website — they receive an Urdu alert every morning telling them whether to **BECHO** (sell) or **INTEZAAR KAREIN** (wait).

```
🌾 Kisan AI — Mandi Alert

Fasal: Tamatar | Lahore Mandi
Aaj ki Qeemat: PKR 30.50/kg

✅ BECHO — Aaj Farokht Karein
Qeemat 3 din ke peak par hai. Kal girne ki umeed hai.

Kal subah phir milenge 🙏
```

---

## Architecture

```mermaid
flowchart TD
    CS([☁️ Cloud Scheduler\n06:00 PKT daily]) -->|publishes| ST([📨 Pub/Sub\nscrape-trigger])
    ST --> SA[🕷️ Scraping Agent\nCloud Run Function]
    SA -->|HTTP fetch\nBeautifulSoup| AMIS[(🌐 AMIS Punjab\nMandi Portal)]
    AMIS -->|raw HTML prices| SA
    SA -->|write price records| FP[(🔥 Firestore\nprices/crop/city/date)]
    SA -->|publishes| PU([📨 Pub/Sub\nprices-updated])
    PU --> AA[🤖 Analysis Agent\nCloud Run Function]
    FP -->|7-day history| AA
    AA -->|SELL/WAIT prompt| GK([⚡ Groq AI\nLlama 3.1 8B])
    GK -->|recommendation JSON| AA
    AA -->|write recommendation| FR[(🔥 Firestore\nrecommendations/)]
    AA -->|publishes| AD([📨 Pub/Sub\nanalysis-done])
    AD --> DP[📲 Alert Dispatcher\nCloud Run Function]
    FR -->|fetch recommendation| DP
    FN[(🔥 Firestore\nfarmers/)] -->|active farmers list| DP
    DP -->|Urdu WhatsApp alerts| WA([💬 WhatsApp\nBusiness API])
    WA -->|morning alert| FM([👨‍🌾 Registered Farmers])

    RW[🪝 Registration Webhook\nCloud Run HTTPS] <-->|REGISTER/STATUS/STOP| WA
    RW -->|upsert farmer| FN

    DB[📊 Streamlit Dashboard\nCloud Run] -->|read prices & alerts| FP
    DB -->|read recommendations| FR
    DB -->|read farmer stats| FN

    style CS fill:#4285F4,color:#fff
    style ST fill:#EA4335,color:#fff
    style PU fill:#EA4335,color:#fff
    style AD fill:#EA4335,color:#fff
    style SA fill:#34A853,color:#fff
    style AA fill:#34A853,color:#fff
    style DP fill:#34A853,color:#fff
    style RW fill:#34A853,color:#fff
    style DB fill:#34A853,color:#fff
    style AMIS fill:#FBBC05,color:#000
    style GK fill:#F55036,color:#fff
    style FP fill:#FF6D00,color:#fff
    style FR fill:#FF6D00,color:#fff
    style FN fill:#FF6D00,color:#fff
    style WA fill:#25D366,color:#fff
    style FM fill:#1A6B4A,color:#fff
```
---

## Tech Stack

| Component | Technology |
|---|---|
| Runtime | Python 3.11 |
| Infrastructure | Google Cloud (Cloud Run Functions, Pub/Sub, Firestore, Scheduler, Secret Manager) |
| AI | Groq API — Llama 3.1 8B Instant |
| Messaging | WhatsApp Business API (Meta Graph API v18) |
| SMS Fallback | Twilio |
| Web Scraping | requests + BeautifulSoup4 (AMIS Punjab) |
| Dashboard | Streamlit + Plotly + Folium |
| Database | Cloud Firestore (Native mode) |
| Secrets | Google Secret Manager |
| CI/CD | Google Cloud Build |
| Region | asia-south1 (Mumbai) |

---

---

## Pub/Sub Event Chain

```mermaid
sequenceDiagram
    participant CS as Cloud Scheduler
    participant SA as Scraping Agent
    participant AA as Analysis Agent
    participant DP as Alert Dispatcher
    participant GK as Groq AI
    participant FS as Firestore
    participant WA as WhatsApp API
    participant FM as Farmer

    CS->>SA: publish scrape-trigger (06:00 PKT)
    SA->>SA: fetch AMIS Punjab HTML
    SA->>GK: extract prices from HTML
    GK-->>SA: structured price JSON
    SA->>FS: write prices/crop/city/date
    SA->>AA: publish prices-updated

    AA->>FS: read 7-day price history
    AA->>GK: analyze trend → SELL or WAIT?
    GK-->>AA: {action, reason, confidence}
    AA->>FS: write recommendations/crop/city/date
    AA->>DP: publish analysis-done

    DP->>FS: fetch recommendation
    DP->>FS: query active farmers (crop/city)
    DP->>WA: send Urdu WhatsApp alert
    WA->>FM: 🌾 Mandi Alert (SELL/WAIT)
    DP->>FS: log delivery status
```
---

## Farmer Commands

Farmers interact entirely through WhatsApp. No app download required.

| Command | Example | Response |
|---|---|---|
| `REGISTER {crop} {city}` | `REGISTER TAMATAR LAHORE` | Urdu confirmation + subscription details |
| `STATUS` | `STATUS` | Active subscription, crop, city, alerts received |
| `STOP` | `STOP` | Subscription paused, can reactivate anytime |

**Supported crops:** gehun, tamatar, pyaz, aloo, aam, chawal

**Supported cities:** Lahore, Karachi, Faisalabad, Multan, Rawalpindi

---

## Getting Started

### Prerequisites

- Google Cloud project with billing enabled
- Python 3.11+
- `gcloud` CLI installed and authenticated
- Meta Developer account with WhatsApp Business API access
- Groq API key from [console.groq.com](https://console.groq.com)

### 1. Clone the repository

```bash
git clone https://github.com/kousar-saeed/kisan-ai.git
cd kisan-ai
```

### 2. Set up environment variables

```bash
cp .env.example .env
# Fill in your actual values
```

```env
GOOGLE_CLOUD_PROJECT=your-project-id
GROK_API_KEY=gsk_...
WHATSAPP_TOKEN=your_meta_token
WHATSAPP_PHONE_NUMBER_ID=your_phone_number_id
WHATSAPP_WEBHOOK_VERIFY_TOKEN=your_verify_token
DASHBOARD_PASSWORD=your_dashboard_password
```

### 3. Enable Google Cloud APIs

```bash
gcloud services enable \
  cloudfunctions.googleapis.com \
  run.googleapis.com \
  pubsub.googleapis.com \
  firestore.googleapis.com \
  cloudscheduler.googleapis.com \
  secretmanager.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com \
  eventarc.googleapis.com
```
---

## Estimated Monthly Cost

At 10,000 registered farmers:

| Resource | Est. Cost (USD) |
|---|---|
| Cloud Run Functions | ~$2 |
| Groq API (analysis) | ~$5 |
| Firestore | ~$3 |
| WhatsApp Business API | ~$90 |
| Cloud Run (dashboard) | ~$5 |
| **Total** | **~$105/month** |

---

## Built With

This project was built as part of the **Google AI Seekho 2026** program.

Google Cloud badges earned during development:

| Badge | Type |
|---|---|
| Introduction to Generative AI | Completion Badge |
| Introduction to Large Language Models | Completion Badge |
| Introduction to AI Agents | Completion Badge |
| Prompt Design in Vertex AI | Skill Badge |
| Build a Website on Google Cloud | Skill Badge |

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/urdu-voice-alerts`)
3. Commit your changes (`git commit -m 'Add Urdu voice note alerts'`)
4. Push to the branch (`git push origin feature/urdu-voice-alerts`)
5. Open a Pull Request

---
---

## Author

**Kousar Saeed**

[GitHub](https://github.com/kousar-saeed) · [LinkedIn](https://linkedin.com/in/kousar-saeed) · [Google Skills](https://www.skills.google/public_profiles/4c911159-0d39-47fb-ad05-bd2733d921f5)

---

<div align="center">
Built for Pakistan's farmers. Powered by Google Cloud. 🇵🇰
</div>
