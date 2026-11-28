# 🚀 AI BDR Lead Enrichment & Outreach Agent

An autonomous, Human-in-the-Loop (HITL) Business Development Representative (BDR) agent built with **LangGraph**, **Gemini 3.5 Flash-Lite**, **Groq**, **Tavily**, **Google Sheets**, and **Telegram**.

The agent discovers event and corporate decision-makers across 4 web channels, qualifies leads, drafts personalized 3-line outreach pitches, and enforces human review before dispatching emails.

---

**Outputs**

Agent Interaction 

![1795874589459](./image/readme/1795874589459.png)

![1795874632947](./image/readme/1795874632947.png)

Agent Finding results

![1795874708762](./image/readme/1795874708762.png)

BackGround API calls

![1795874687492](./image/readme/1795874687492.png)

Lead Contact Storing in google sheets

![1795874807844](./image/readme/1795874807844.png)

## 🎥 Live Demo

<p align="center">
  <a href="http://www.youtube.com/watch?v=6LRc3wePvQs" target="_blank">
    <img src="https://i.ytimg.com/vi/6LRc3wePvQs/hqdefault.jpg" alt="End-to-End AI Sales & Lead Gen Agent Demo" width="720" />
  </a>
</p>

<p align="center">
  ▶️ <a href="http://www.youtube.com/watch?v=6LRc3wePvQs" target="_blank"><strong>Watch the full walkthrough on YouTube</strong></a>
</p>

---

## ✨ Key Features

- **Resilient Hybrid Input Parser:** Understands both structured commands (`Find event leads for Zomato in Mumbai`) and natural phrasing (`Capgemini event leads Mumbai`) using a 0-token Regex fast-path + Gemini LLM fallback.
- **4-Source Search Rotation:** Automatically rotates queries across LinkedIn Profiles, LinkedIn/Web, Maps & Business Directories (Justdial/IndiaMART), and Event Press/PR.
- **Company-Scoped Deduplication:** Prevents contacting the same person twice within a company while allowing fresh searches across new companies.
- **Adaptive Human-in-the-Loop (HITL) Review:**
  - **1 Lead:** Instant 1-click `[ ✅ Approve & Send ]` / `[ ❌ Reject ]` buttons inside Telegram.
  - **2–5 Leads (Batch):** Logs drafts to Google Sheets as `PENDING_REVIEW` for bulk editing and dispatches approved rows via `/send_approved`.
- **Dual-Key Token Optimization:** Splits extraction and pitch generation across two Gemini API keys with automatic Groq (`llama-3.3-70b-versatile`) failover and 65% Tavily snippet pruning.

---

## 🛠️ Complete Setup Guide

### Step 1: Clone & Install Dependencies

```powershell
git clone [https://github.com/rox881/BDR-agent.git](https://github.com/rox881/BDR-agent.git)
cd BDR-agent

python -m venv tvenv
.\tvenv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Step 2: Create the Telegram Bot (`@BotFather`)

1. Open Telegram and message **`@BotFather`**.
2. Send `/newbot`, choose a display name (e.g., `GoPratle BDR Agent`), and pick a unique username ending in `bot`.
3. Copy the **HTTP API Token** returned by `@BotFather` for `TELEGRAM_BOT_TOKEN` in `.env`.

### Step 3: Set Up Google Sheets CRM & Service Account

1. **Enable APIs in Google Cloud Console:**
   - Open [Google Cloud Console](https://console.cloud.google.com/), create a project, and enable both **Google Sheets API** and **Google Drive API**.
2. **Create Service Account Credentials:**
   - Go to **IAM & Admin → Service Accounts → Create Service Account**.
   - Open the account → **Keys → Add Key → Create new key (JSON)**.
   - Save the JSON file in the project root folder (matching the credential path configured in `stage3_actions.py`).
3. **Create & Share the Google Sheet:**
   - Create a new Google Sheet named **`GoPratle_BDR_Leads`**.
   - Open your Service Account JSON file, copy the `"client_email"` address, and **Share** `GoPratle_BDR_Leads` with that email as **Editor**.
   - Paste these exact **12 column headers** into **Row 1** (`A1:L1`):
     ```text
     Company | City | Lead Name | Role | profile_url | Email | phone_number | Score | 3-Line Pitch | Follow-up Copy | Status | Follow-UP At
     ```

### Step 4: Configure Environment Variables (`.env`)

Create a `.env` file in the root directory:

```env
# Telegram & Search
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TAVILY_API_KEY=your_tavily_api_key

# Dual Gemini API Keys & Models
GEMINI_EXTRACTION_KEY=your_first_gemini_api_key
GEMINI_PITCH_KEY=your_second_gemini_api_key
GEMINI_EXTRACTION_MODEL=gemini-3.5-flash-lite
GEMINI_PITCH_MODEL=gemini-3.5-flash-lite

# Groq Backup LLM
GROQ_API_KEY=your_groq_api_key

# Outbound Email / Sandbox Config
SMTP_EMAIL=your_sender_gmail@gmail.com
SMTP_APP_PASSWORD=your_16_char_google_app_password
TEST_RECIPIENT=your_test_inbox@gmail.com
```

### Step 5: Run the Agent

```powershell
python -u main.py
```

Open your bot in Telegram, send `/start`, and type any company and city (e.g., `Capgemini event leads Mumbai` or `Zomato Gurgaon`).

---

## 📚 Detailed Documentation (`docs/`)

| Document                                                                             | Description                                                                       |
| :----------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------- |
| [**01. System Architecture**](./docs/01_architecture.md)                        | 3-stage pipeline design, LangGraph state machine, and module responsibilities.    |
| [**02. HITL Workflow & Sheet Schema**](./docs/02_hitl_and_database.md)          | Single vs. batch approval flow and the 12-column Google Sheets CRM structure.     |
| [**03. Token Optimization & Search**](./docs/03_optimization_and_resilience.md) | Stage-by-stage token usage, payload pruning, dual-key setup, and venue fallbacks. |
| [**04. Setup & Troubleshooting**](./docs/04_setup_and_troubleshooting.md)       | Advanced configuration, Service Account details, and root-cause error fixes.      |
