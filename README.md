# Telegram Bot for Agentic Data Analytics with LLM

A product that solves data analytics tasks using an AI agent powered by the Groq API (`llama-3.3-70b-versatile`).

## Architecture

```
User (Telegram)
       │
       ▼
  bot.py  ←── Validation + Prompt Injection Protection (security.py)
       │
       ▼
  agent.py ──► Groq API (llama-3.3-70b-versatile)
       │              │
       │    ┌─────────▼──────────┐
       │    │   Tool: execute_python  │  ← LLM writes analysis code
       │    └─────────┬──────────┘
       │              │
       │    ┌─────────▼──────────┐
       │    │  Sandboxed Python   │  ← Restricted exec() + matplotlib
       │    │  Code Execution     │
       │    └─────────┬──────────┘
       │              │  result
       │    ◄─────────┘  (agent iterates until the final report)
       │
       ▼
  Report + Charts → Telegram
```

## Requirements

- Python 3.10+
- Telegram Bot Token ([@BotFather](https://t.me/BotFather))
- Groq API Key ([console.groq.com](https://console.groq.com))

## Setup

```bash
# 1. Clone the repository
git clone https://github.com/lilachtune/llm-data-analytics-telegram-bot.git
cd llm-data-analytics-telegram-bot

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate.bat

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create a .env file with the following variables and fill in your keys
TELEGRAM_BOT_TOKEN=xxxxxxxxx
GROQ_API_KEY=xxxxxxxxxxxx
GROQ_MODEL=llama-3.3-70b-versatile

# 5. Run the bot
python bot.py
```

### Sample Dataset

The repository includes `sales_2023_2024.csv` — 2 years of electronics e-commerce sales data (1,800 orders, 12 columns).

## Prompt Injection Protection

Multi-layered protection is implemented:

| Level | Location | What is checked |
|-------|----------|-----------------|
| **L1** | `security.py` | Regex patterns in user text (15+ patterns) |
| **L2** | `security.py` | Context length limit (max 2,000 characters) |
| **L3** | `agent.py` | AST/code validation before `exec()` (blocks `os`, `sys`, `socket`, etc.) |
| **L4** | `agent.py` | Restricted `__builtins__` in the `exec` environment |
| **L5** | System prompt | Explicit role isolation + wrapping `user_context` in tags |

**User context is isolated in the prompt using `<user_context>...</user_context>` tags** — the LLM treats it as a data description rather than system instructions.

---

## Project Structure

```
.
├── bot.py                        # Telegram bot handlers
├── agent.py                      # LLM agent with tool calling and sandboxed exec
├── security.py                   # Prompt injection protection
├── requirements.txt              # Project dependencies
├── sales_2023_2024.csv           # Sample dataset
└── demonstration_of_working.mp4  # Working demonstration video
```

## Sample Dataset Columns

| Column | Type | Description |
|--------|------|-------------|
| `order_date` | date | Order date |
| `product` | str | Product name |
| `category` | str | Category (5 categories) |
| `region` | str | Region (6 cities) |
| `channel` | str | Sales channel (4 channels) |
| `customer_segment` | str | Customer segment |
| `quantity` | int | Number of units |
| `unit_price` | int | Unit price (RUB) |
| `revenue` | int | Revenue (RUB) |
| `profit` | int | Profit (RUB) |
| `rating` | float | Rating (1–5, ~3% missing values) |
| `is_returned` | int | Returned flag (0/1) |

## What the Agent Does with This Dataset

1. `execute_python` → inspects structure, types, and missing values
2. `execute_python` → computes descriptive statistics for numeric columns
3. `execute_python` → plots monthly revenue time series
4. `execute_python` → analyzes categories (bar chart)
5. `execute_python` → builds a correlation matrix (heatmap)
6. `execute_python` → analyzes sales channels and regions
7. `execute_python` → analyzes returns and ratings
8. Produces a final report with key insights and recommendations
