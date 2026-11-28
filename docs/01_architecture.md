
# 🏗️ System Architecture & Data Flow

## 1. High-Level Pipeline Overview

The agent is divided into three decoupled stages orchestrated by `main.py`:

```mermaid
flowchart TD
    User([Telegram User]) -->|Natural Text Query| S1[Stage 1: Hybrid Input Parser\nstage1_bot.py]
    S1 -->|Company + City| Count[Inline Count Selector: 1 to 5 Leads\nmain.py]
    Count -->|Check Existing Company Leads| GS[(Google Sheets CRM\n12 Columns)]
    Count -->|Invoke N Times| S2[Stage 2: LangGraph Engine\nstage2_graph.py]

    subgraph LangGraph State Machine
        Search[Node 1: search_lead\n4-Source Tavily Router] --> Extract[Node 2: extract_and_qualify\nGemini Key 1 + Groq Fallback]
        Extract -->|Score < 5 or Duplicate\nRetries < 3| Search
        Extract -->|Qualified Lead or\nManagement Desk Fallback| Pitch[Node 3: generate_pitch\nGemini Key 2 + Groq Fallback]
    end

    Pitch -->|Log as PENDING_REVIEW| S3[Stage 3: CRM & Outreach\nstage3_actions.py]
    S3 --> GS
    S3 -->|Count == 1| TG_HITL[Telegram Inline Buttons\nApprove & Send / Reject]
    S3 -->|Count 2..5| Sheet_HITL[Google Sheet Review\nChange Status -> APPROVED + /send_approved]
```

---

## 2. Module Responsibilities

| File                  | Role                         | Key Components                                                                                                                            |
| :-------------------- | :--------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| `main.py`           | Async Orchestrator & UI      | Handles Telegram polling, `[1..5]` inline buttons, batch loop pacing, HITL callbacks, and `NEXT_INPUT_HINT` prompts.                  |
| `stage1_bot.py`     | Hybrid Input Parser          | Uses 0-token Regex for `for <company> in <city>` and falls back to `gemini-3.5-flash-lite` (`LeadQuery`) for free-form text.        |
| `stage2_graph.py`   | LangGraph BDR Engine         | Manages `AgentState`, 4-source Tavily rotation, snippet pruning, lead qualification, brand-alias matching, and 3-line pitch generation. |
| `stage3_actions.py` | Persistence & Email Dispatch | Connects to Google Sheets via `gspread`, filters company-scoped duplicates, logs 12-column rows, and dispatches `APPROVED` emails.    |

---

## 3. LangGraph State Schema (`AgentState`)

```python
class AgentState(TypedDict):
    company: str               # Target organization name
    city: str                  # Target city
    existing_leads: list[str]  # Previously logged names/URLs for this company
    source_index: int          # Starting search channel index (0..3)
    raw_results: list[dict]    # Pruned Tavily snippets (max 300 chars each)
    lead_name: str             # Decision-maker name or '<Company> Management Desk'
    lead_role: str             # Job title
    profile_url: str           # LinkedIn or directory URL
    email: str                 # Public email or 'Not publicly mentioned'
    phone_number: str          # Public phone or 'Not publicly mentioned'
    qualification_score: int   # Fit score (1-10)
    qualification_reason: str  # 1-line justification
    pitch: str                 # Tailored 3-line GoPratle outreach email
    follow_up: str             # 2-line follow-up message
    retries: int               # Source rotation counter (max 3 attempts per lead)
```

---

## 4. End-to-End Execution Steps

* [ ] 
* [ ] 
* **Input Parsing (`stage1_bot.py`):** Extracts `company` and `city` from the user's Telegram message via regex or LLM fallback.
* **Batch Count Selection (`main.py`):** Prompts the user with inline buttons (`1` to `5`) to choose how many leads to discover.
* **Company Deduplication (`stage3_actions.py`):** Reads existing leads from Google Sheets filtered strictly by Column A (`Company`).
* **Multi-Source Search & Qualification (`stage2_graph.py`):** Queries Tavily across 4 sources, prunes snippets to 300 characters, scores the lead (`1–10`), and generates a 3-line pitch + 2-line follow-up.
* **HITL Review & Dispatch (`stage3_actions.py` & `main.py`):** Logs leads as `PENDING_REVIEW` and routes single leads to Telegram buttons or batch leads to Google Sheets (`/send_approved`).
