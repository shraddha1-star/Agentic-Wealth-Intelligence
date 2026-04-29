# Agentic Wealth Intelligence

Most 10-K analysis still happens the same way it did twenty years ago — an analyst reads, highlights, and manually synthesizes hundreds of pages per filing. The process is slow, inconsistent across analysts, and doesn't scale when you're running diligence on multiple targets at once.

This system replaces that workflow with a pipeline of specialized AI agents that read, extract, and reason over SEC filings autonomously. The output is structured, consistent, and ready for analyst review in minutes.

---

## The problem it solves

When a deal team opens a 10-K, they're usually looking for three things: how the business is actually performing beneath the reported numbers, whether any debt terms create near-term risk, and what legal or regulatory exposure could affect valuation or deal structure.

Finding those answers manually means reading a 200-page document with no guarantee you caught everything. This system finds them programmatically, every time, across as many filings as you need.

---

## What comes out

For any given 10-K, the system returns:

- Segment-level revenue trends and margin patterns
- Debt covenant terms, including proximity to breach thresholds
- Legal and regulatory risk flags material to M&A or portfolio decisions
- Synthesized narrative an analyst can act on immediately

Compared to a manual workflow, synthesis time dropped by around 85%. On a team running parallel diligence across several targets, that compounds quickly.

---

## How the system works

**Agent orchestration — LangGraph**  
The pipeline isn't a single model call. It's a graph of specialized agents — one parses and chunks the filing, one extracts financial data, one handles covenant and legal language, one synthesizes the outputs into a coherent view. LangGraph manages the stateful flow between them, including feedback loops where one agent's output changes what another looks for.

**Retrieval — MongoDB Atlas + NVIDIA NIM**  
Embeddings are stored in MongoDB Atlas. NVIDIA NIM handles retrieval at the speed and concurrency you need when processing multiple filings simultaneously — standard retrieval infrastructure tends to degrade under parallel load in ways that become obvious quickly.

**Reasoning — OpenAI advanced models**  
Financial analysis is a domain where a wrong inference has real consequences. The pipeline is built around precision over throughput, so the reasoning layer uses OpenAI's o-series models rather than optimizing for response time.

**Data privacy — Model Context Protocol (MCP)**  
Institutional data can't flow through third-party services without controls. MCP creates an encrypted, access-controlled channel between the reasoning engine and the database. The architecture is designed so that sensitive filing data never leaves the pipeline boundary unintentionally.

---

## Stack

| Component | Technology |
|---|---|
| Agent orchestration | LangGraph |
| Document parsing | LangChain |
| Vector database | MongoDB Atlas |
| RAG infrastructure | NVIDIA AI Enterprise + NIM |
| Reasoning layer | OpenAI o-series |
| Privacy layer | Model Context Protocol (MCP) |
| Language | Python 3.11+ |

---

## Setup

```bash
git clone https://github.com/your-username/agentic-wealth-intelligence.git
cd agentic-wealth-intelligence
pip install -r requirements.txt
cp .env.example .env
python main.py --ticker MSFT --filing 10-K --year 2024
```

Required environment variables are documented in `.env.example`.

---

## Where this is heading

The current system handles single-filing analysis well. The next layer is comparative — running the same extraction across a peer group or tracking how a company's covenant language and risk disclosures shift year over year. That's where the real signal for portfolio monitoring lives.
