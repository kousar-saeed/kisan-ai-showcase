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

## Project Structure

```
KisanAI/
├── functions/
│   ├── scraping-agent/          # Scrapes AMIS Punjab daily prices
│   │   ├── main.py
│   │   ├── scraper.py           # BeautifulSoup price extractor
│   │   ├── shared/
│   │   └── requirements.txt
│   ├── analysis-agent/          # Groq AI trend analysis
│   │   ├── main.py
│   │   ├── shared/
│   │   └── requirements.txt
│   ├── alert-dispatcher/        # WhatsApp message sender
│   │   ├── main.py
│   │   ├── shared/
│   │   └── requirements.txt
│   └── registration-webhook/    # Inbound WhatsApp handler
│       ├── main.py
│       ├── shared/
│       └── requirements.txt
├── dashboard/                   # Streamlit NGO dashboard
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── shared/                      # Shared utilities
│   ├── firestore_client.py
│   ├── grok_client.py           # Groq API wrapper
│   ├── whatsapp_client.py
│   ├── pubsub_utils.py
│   ├── secrets.py
│   └── sms_client.py
├── tests/
│   ├── test_scraping.py
│   ├── test_analysis.py
│   └── test_dispatcher.py
├── scripts/
│   └── seed_farmers.py
├── cloudbuild.yaml
├── .env.example
└── README.md
```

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

## Firestore Data Model

```
prices/
  {crop}/
    {city}/
      {YYYY-MM-DD}
        price_pkr_per_kg: float
        unit: string
        source_url: string
        scraped_at: timestamp

recommendations/
  {crop}/
    {city}/
      {YYYY-MM-DD}
        action: "SELL" | "WAIT"
        reason: string (Roman Urdu)
        confidence: float (0.0–1.0)
        price_outlook: "UP" | "DOWN" | "STABLE"
        model_used: string

farmers/
  {phone}
    crop: string
    city: string
    active: boolean
    alerts_received: int
    registered_at: timestamp
    last_alert_at: timestamp

delivery_logs/
  {messageId}
    phone: string
    status: string
    timestamp: timestamp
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

### 4. Create infrastructure

```bash
# Firestore database
gcloud firestore databases create --location=asia-south1

# Pub/Sub topics
gcloud pubsub topics create scrape-trigger
gcloud pubsub topics create prices-updated
gcloud pubsub topics create analysis-done
gcloud pubsub topics create dispatch-complete
gcloud pubsub topics create retry-queue

# Service account
gcloud iam service-accounts create kisan-sa \
  --display-name="Kisan AI Service Account"

# Grant roles
for ROLE in \
  roles/datastore.user \
  roles/pubsub.publisher \
  roles/pubsub.subscriber \
  roles/secretmanager.secretAccessor \
  roles/run.invoker; do
  gcloud projects add-iam-policy-binding YOUR_PROJECT \
    --member="serviceAccount:kisan-sa@YOUR_PROJECT.iam.gserviceaccount.com" \
    --role="$ROLE"
done
```

### 5. Add secrets to Secret Manager

```bash
echo -n "your_groq_key" | gcloud secrets create GROK_API_KEY --data-file=-
echo -n "your_whatsapp_token" | gcloud secrets create WHATSAPP_TOKEN --data-file=-
echo -n "your_phone_number_id" | gcloud secrets create WHATSAPP_PHONE_NUMBER_ID --data-file=-
echo -n "kisan-ai-webhook-2026" | gcloud secrets create WHATSAPP_WEBHOOK_VERIFY_TOKEN --data-file=-
echo -n "your_password" | gcloud secrets create DASHBOARD_PASSWORD --data-file=-
```

### 6. Copy shared utilities into each function

```bash
for fn in scraping-agent analysis-agent alert-dispatcher registration-webhook; do
  cp -r shared functions/$fn/
done
```

### 7. Deploy Cloud Run Functions

```bash
# Scraping agent
cd functions/scraping-agent
gcloud functions deploy scraping-agent \
  --gen2 --runtime=python311 --region=asia-south1 \
  --trigger-topic=scrape-trigger \
  --entry-point=handle_scrape_trigger \
  --memory=1GB --timeout=540s --max-instances=10 \
  --service-account=kisan-sa@YOUR_PROJECT.iam.gserviceaccount.com \
  --set-secrets="GROK_API_KEY=GROK_API_KEY:latest"

# Analysis agent
cd ../analysis-agent
gcloud functions deploy analysis-agent \
  --gen2 --runtime=python311 --region=asia-south1 \
  --trigger-topic=prices-updated \
  --entry-point=handle_prices_updated \
  --memory=512MB --timeout=120s --max-instances=20 \
  --service-account=kisan-sa@YOUR_PROJECT.iam.gserviceaccount.com \
  --set-secrets="GROK_API_KEY=GROK_API_KEY:latest"

# Alert dispatcher
cd ../alert-dispatcher
gcloud functions deploy alert-dispatcher \
  --gen2 --runtime=python311 --region=asia-south1 \
  --trigger-topic=analysis-done \
  --entry-point=handle_analysis_done \
  --memory=256MB --timeout=300s --max-instances=20 \
  --service-account=kisan-sa@YOUR_PROJECT.iam.gserviceaccount.com \
  --set-secrets="WHATSAPP_TOKEN=WHATSAPP_TOKEN:latest,WHATSAPP_PHONE_NUMBER_ID=WHATSAPP_PHONE_NUMBER_ID:latest"

# Registration webhook
cd ../registration-webhook
gcloud functions deploy registration-webhook \
  --gen2 --runtime=python311 --region=asia-south1 \
  --trigger-http --allow-unauthenticated \
  --entry-point=handle_webhook \
  --memory=256MB --timeout=30s --max-instances=20 \
  --service-account=kisan-sa@YOUR_PROJECT.iam.gserviceaccount.com \
  --set-secrets="WHATSAPP_TOKEN=WHATSAPP_TOKEN:latest,WHATSAPP_WEBHOOK_VERIFY_TOKEN=WHATSAPP_WEBHOOK_VERIFY_TOKEN:latest"
```

### 8. Deploy dashboard

```bash
cd ../../dashboard
cp -r ../shared .
gcloud run deploy kisan-dashboard \
  --source=. --region=asia-south1 \
  --allow-unauthenticated --memory=512Mi --cpu=1 \
  --service-account=kisan-sa@YOUR_PROJECT.iam.gserviceaccount.com \
  --set-secrets="DASHBOARD_PASSWORD=DASHBOARD_PASSWORD:latest"
```

### 9. Set up daily scheduler

```bash
gcloud scheduler jobs create pubsub daily-scrape-trigger \
  --location=asia-south1 \
  --schedule="0 1 * * *" \
  --time-zone="UTC" \
  --topic=scrape-trigger \
  --message-body='{"crops":["wheat","tomato","onion","potato","mango","rice"],"cities":["Lahore","Karachi","Faisalabad","Multan","Rawalpindi"]}'
```

### 10. Register WhatsApp webhook

In Meta Developer Console → WhatsApp → Configuration:
- **Callback URL:** `https://REGION-PROJECT.cloudfunctions.net/registration-webhook`
- **Verify Token:** value from `WHATSAPP_WEBHOOK_VERIFY_TOKEN` secret
- **Subscribe to:** `messages`

---

## Testing the Pipeline

```bash
# Trigger a manual scrape
gcloud pubsub topics publish scrape-trigger \
  --message='{"crops":["tomato"],"cities":["Lahore"],"date":"2026-05-02"}'

# Check scraping logs
gcloud functions logs read scraping-agent --gen2 --region=asia-south1 --limit=20

# Check analysis logs
gcloud functions logs read analysis-agent --gen2 --region=asia-south1 --limit=20

# Inject a test recommendation (for testing alerts before 3 days of data)
python3 -c "
from google.cloud import firestore
db = firestore.Client(project='YOUR_PROJECT')
db.collection('recommendations').document('tomato').collection('Lahore').document('2026-05-02').set({
    'action': 'SELL',
    'reason': 'Aaj qeemat peak par hai. Kal girne ki umeed hai.',
    'confidence': 0.85,
    'price_outlook': 'DOWN'
})
print('Done')
"

# Trigger alert dispatcher
gcloud pubsub topics publish analysis-done \
  --message='{"crops":["tomato"],"cities":["Lahore"],"date":"2026-05-02"}'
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

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Author

**Kousar Saeed**
Final Year CS Student — FAST-NUCES Karachi

[GitHub](https://github.com/kousar-saeed) · [LinkedIn](https://linkedin.com/in/kousar-saeed) · [Google Skills](https://www.skills.google/public_profiles/4c911159-0d39-47fb-ad05-bd2733d921f5)

---

<div align="center">
Built for Pakistan's farmers. Powered by Google Cloud. 🇵🇰
</div>