# AI Job Application Agent

An agentic AI workflow built on n8n that autonomously discovers, recommends, and tracks internship opportunities for engineering students — using a LangChain Agent powered by GPT, real-time web search via SerpAPI, and direct Gmail + Google Sheets integration.

---

## What It Does

You tell the agent: *"Find me ML internships in Bangalore for 2026."*

The agent then:

1. **Searches the live web** (SerpAPI) for relevant job boards, hiring lists, and company announcements — using engineered search strategies, not pre-decided company queries
2. **Reasons over the results** with GPT to identify the top 3 most relevant opportunities
3. **Emails you the recommendations** via Gmail (autonomously composed message)
4. **Logs the application** into a Google Sheets tracker so you never lose track of what you've applied to

All without you copy-pasting from job boards or maintaining a manual application log.

## Architecture

```mermaid
graph TB
    User([User chat input]) --> Agent
    Agent[🤖 LangChain Agent] <--> LLM[OpenAI GPT<br/>Reasoning Engine]
    Agent <--> Memory[Simple Memory<br/>Multi-turn Context]

    subgraph Tools[Agent Tools]
        SerpAPI[🔍 SerpAPI<br/>Live Web Search]
        Gmail[📧 Gmail<br/>Send Email]
        Sheets[📊 Google Sheets<br/>Log Application]
    end

    Agent <--> Tools

    Gmail --> EmailOut([📨 Recommendations emailed])
    Sheets --> LogOut([📋 Tracker updated])
```

## Key Engineering Decisions

**Why an Agent (not a single LLM call)?**
A flat prompt-response chatbot can only return what GPT already knows. An agent with tools can perform live web search, send real emails, and write to live spreadsheets — turning the LLM from a recommendation engine into an autonomous workflow.

**Why a structured system prompt with GOOD/BAD examples?**
LLM agents drift toward what's familiar. Without explicit guardrails, GPT defaults to "search Flipkart careers" because it's seen those queries in training. The system prompt forces *broad discovery queries* (e.g., *"AI startups hiring interns Bangalore 2026"*) instead of pre-decided company-specific ones — leading to wider, more relevant result sets.

**Why memory?**
Conversational continuity. The user can refine: *"Show me only ones requiring less than 1 year experience"* — and the agent remembers the prior search context.

## Tech Stack

- **n8n** — workflow orchestration platform
- **LangChain Agent** — multi-tool agent pattern
- **OpenAI GPT** — language model
- **SerpAPI** — real-time web search
- **Gmail API** — autonomous email
- **Google Sheets API** — application tracking

## Files

- `ai-job-application-agent.json` — n8n workflow export (sanitized, ready to import)

## How to Reproduce

**1. Self-host n8n locally** (free, no trial limits):
```bash
npx n8n
```
This launches the n8n editor at `http://localhost:5678`.

**2. Import the workflow:**
- In the n8n editor, click **Workflows** → **Import from File** → select `ai-job-application-agent.json`

**3. Configure credentials:**
You'll need to add your own credentials for each integration:
- OpenAI API key
- Google OAuth (Gmail + Sheets)
- SerpAPI key (free tier available at serpapi.com)

**4. Update the Google Sheet ID:**
The workflow references a placeholder Sheet ID — replace `YOUR_GOOGLE_SHEET_ID_HERE` in the Google Sheets node with your own sheet's ID.

**5. Activate the workflow** and send a chat message to test.

## Future Improvements

- Add a Telegram trigger so the agent runs on demand from any device
- Use vector embeddings to dedupe similar job listings across multiple SerpAPI queries
- Add LinkedIn scraping for direct application links

## Credits

Built by Yashvardhan Chaudhry — B.E. Computer Science, Thapar Institute (2024–2028).
