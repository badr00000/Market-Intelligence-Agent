# 🧠 Market Intelligence Automation Agent

> **Automated daily tech research assistant** — monitors 10+ sources, analyzes trends with AI, and delivers a morning briefing to your Telegram. Built entirely on a **free stack**.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange?style=for-the-badge&logo=n8n)
![Groq](https://img.shields.io/badge/Groq-LLaMA%203.3%2070B-blue?style=for-the-badge)
![Telegram](https://img.shields.io/badge/Telegram-Bot-2CA5E0?style=for-the-badge&logo=telegram)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Database-34A853?style=for-the-badge&logo=google-sheets)
![Cost](https://img.shields.io/badge/Monthly%20Cost-%240-brightgreen?style=for-the-badge)

---

## 📌 What Does It Do?

Instead of manually browsing tech news every morning, this agent runs automatically at **7 AM Cairo time** and delivers a structured intelligence report directly to your Telegram.

**Every day it:**
1. 📡 Pulls articles from **10 RSS feeds** (TechCrunch, Wired, VentureBeat, The Verge, AWS Blog, OpenAI Blog, and more)
2. 🔍 Filters by **custom keywords** relevant to your field
3. 🤖 Sends top articles to **Groq AI (LLaMA 3.3 70B)** for deep analysis
4. 📊 Extracts trends, opportunities, and threats
5. 📱 Sends a formatted **Telegram report** with bullet points and scores
6. 🗂️ Saves everything to **Google Sheets** for historical tracking

---

## 🏗️ Workflow Architecture

```
⏰ Cron Trigger (7 AM)
        │
        ▼
⚙️  Config Node  ──── RSS Sources (10 feeds) + Keywords
        │
        ▼
🌐  HTTP Fetch  ──── Pulls each RSS feed in parallel
        │
        ▼
🔍  Parse & Filter  ── Extracts articles, scores by keyword match
        │
        ▼
✅  Filter Valid  ──── Removes empty/broken articles
        │
        ▼
📦  Aggregate  ──────── Collects all items into one batch
        │
        ▼
🗂️  Deduplicate  ────── Removes duplicates, ranks top 20
        │
        ▼
🤖  Groq AI Agent  ─── LLaMA 3.3 70B analyzes & extracts insights
        │
        ▼
🔧  Parse Response  ─── Cleans and structures AI output
        │
      ┌─┴─────────────┐
      ▼               ▼
📱 Telegram       📊 Google Sheets
  Morning Report    Historical Archive
```

---

## 📱 Sample Telegram Output

```
🧠 تقرير Market Intelligence
📅 الجمعة، 5 يونيو 2026
🔥 أهمية اليوم: 8/10
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 الملخص التنفيذي
يشهد اليوم تطورات مهمة في مجال AI Agents مع إطلاق
عدة منصات جديدة وتمويلات ضخمة في قطاع الأتمتة...

📈 أبرز التريندات
1️⃣ AI Agents تتجاوز الـ Chatbots كـ use case رئيسي
2️⃣ موجة تمويل جديدة في مجال No-Code Automation
3️⃣ Google و Meta يتسابقان على LLM مفتوح المصدر

💡 فرص يجب مراقبتها
✅ تزايد الطلب على n8n Specialists في السوق
✅ فرصة لبناء Vertical AI Agents متخصصة

⚠️ تحذيرات
🔴 ضغط تنافسي متزايد في سوق الـ SaaS الصغير

📰 أهم المقالات
1. OpenAI Launches New Agent Framework
⭐⭐⭐⭐⭐ (9/10) | OpenAI Blog
💬 إطار عمل جديد يسهّل بناء AI Agents متعددة
🔗 https://openai.com/...
```

---

## 🗂️ Google Sheets Database

Each run appends rows automatically:

| Date | Rank | Title | Source | Importance | Category | Key Insight | Daily Score |
|------|------|-------|--------|------------|----------|-------------|-------------|
| 2026-06-05 | 1 | OpenAI Launches... | OpenAI Blog | 9 | AI | New agent framework... | 8 |
| 2026-06-05 | 2 | Meta releases... | The Verge | 7 | Big Tech | Open source LLM... | 8 |

---

## 💰 Tech Stack — 100% Free

| Component | Tool | Cost |
|-----------|------|------|
| 🔄 Automation Engine | n8n (self-hosted on Render.com) | **$0** |
| 🤖 AI Analysis | Groq API — LLaMA 3.3 70B | **$0** |
| 📱 Notifications | Telegram Bot | **$0** |
| 🗂️ Database | Google Sheets | **$0** |
| ☁️ Hosting | Render.com Free Tier | **$0** |
| **Total** | | **$0/month** |

---

## 🚀 Setup Guide

### Prerequisites
- A free account on: [Groq](https://console.groq.com) · [Render](https://render.com) · [Telegram](https://t.me/BotFather) · Google Account

---

### Step 1 — Host n8n for Free on Render.com

1. Go to [render.com](https://render.com) → **New → Web Service**
2. Choose **Deploy an existing image**
3. Image URL: `n8nio/n8n`
4. Select **Free tier**
5. Add Environment Variable:
   ```
   N8N_BASIC_AUTH_ACTIVE = true
   N8N_BASIC_AUTH_USER   = admin
   N8N_BASIC_AUTH_PASSWORD = yourpassword
   ```
6. Click **Deploy** — your n8n will be live at `https://your-app.onrender.com`

---

### Step 2 — Get Groq API Key (Free AI)

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up → **API Keys → Create Key**
3. Copy the key
4. In n8n: **Credentials → New → Header Auth**
   - **Name:** `Groq API Key`
   - **Header Name:** `Authorization`
   - **Header Value:** `Bearer YOUR_GROQ_KEY`

---

### Step 3 — Create Telegram Bot

1. Open Telegram → search `@BotFather`
2. Send `/newbot` → follow the steps → copy the **Token**
3. Add the token to n8n Telegram credentials
4. **Get your Chat ID:**
   - Send any message to your bot
   - Open: `https://api.telegram.org/botYOUR_TOKEN/getUpdates`
   - Find `"chat": {"id": XXXXXXXXX}` — that's your Chat ID
5. Paste your Chat ID in the Telegram node

---

### Step 4 — Set Up Google Sheets

1. Create a new Google Sheet
2. Rename the first tab to: **`Market Intelligence`**
3. Add these headers in Row 1:

   | A | B | C | D | E | F | G | H | I | J |
   |---|---|---|---|---|---|---|---|---|---|
   | Date | Rank | Title | Source | URL | Importance | Category | Key Insight | Daily Score | Trends |

4. Copy the **Sheet ID** from the URL:
   `https://docs.google.com/spreadsheets/d/`**`THIS_PART`**`/edit`
5. In n8n: **Credentials → Google Sheets OAuth2 → Connect with Google**
6. Paste the Sheet ID in the Google Sheets node

---

### Step 5 — Import & Activate Workflow

1. Download [`workflow/market_intelligence_FREE.json`](./workflow/market_intelligence_FREE.json)
2. In n8n: **Workflows → Import from file**
3. Set all 3 credentials (Groq, Telegram, Google Sheets)
4. Update `YOUR_TELEGRAM_CHAT_ID` and `YOUR_GOOGLE_SHEET_ID`
5. Toggle **Active** → Done ✅

---

## ⚙️ Customization

### Change the RSS Sources
Edit the `Config` node — replace or add any RSS feed:
```javascript
{ url: 'https://your-source.com/feed', source: 'Source Name', category: 'Category' }
```

### Change Keywords for Your Field
```javascript
const keywords = [
  'AI', 'automation',        // Tech keywords
  'fintech', 'payments',     // Finance keywords
  'healthcare', 'medtech',   // Health keywords
  // Add whatever fits your domain
];
```

### Change the Schedule
Edit the Cron node — default is `0 7 * * *` (7 AM daily Cairo time).

---

## 📁 Repository Structure

```
market-intelligence-agent/
│
├── README.md                          ← You are here
├── workflow/
│   └── market_intelligence_FREE.json  ← Import this into n8n
└── screenshots/
    ├── workflow-overview.png           ← Add your own screenshot
    ├── telegram-output.png             ← Add sample Telegram report
    └── google-sheets-output.png        ← Add Sheets screenshot
```

> 💡 **Tip for screenshots:** Run the workflow once, take screenshots of the n8n canvas, the Telegram message, and the Google Sheet — paste them in the `screenshots/` folder for maximum impact.

---

## 🧠 Skills Demonstrated

- **Workflow Automation** — n8n multi-step pipeline design
- **AI Integration** — Prompt engineering with structured JSON output
- **API Usage** — REST APIs, RSS parsing, Telegram Bot API
- **Data Pipeline** — Fetch → Filter → Deduplicate → Analyze → Store
- **Cost Optimization** — Full production system at $0/month
- **Systems Thinking** — Error handling, parallel execution, fallbacks

---

## 👤 Author

Built by **[Your Name]** as a portfolio project demonstrating automation and AI integration skills.

- 🔗 LinkedIn: [your-linkedin]
- 📧 Email: [your-email]

---

## 📄 License

MIT License — free to use, modify, and distribute.
