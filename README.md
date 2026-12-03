# Customer Support Triage & Escalation — AI Ticket Classification, Answer Drafts and SLA Rules

Every incoming support message is classified for language, category, priority and churn risk, personal data is masked, an answer is drafted only from the approved knowledge base, and SLA rules decide whether it is sent automatically, reviewed by an agent or escalated to a manager.

**▶ Live demo:** https://n8n.saizul.com/form/demo-support-triage  
**📄 Case study:** https://saizul.com/project/?id=support-triage-escalation

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

Support inboxes mix angry refund requests with simple delivery questions. Urgent tickets wait behind easy ones, agents type the same answers all day, and managers hear about churn risks only after a bad review.

## Architecture

```mermaid
flowchart LR
  S0["Ticket in<br/><small>WhatsApp · Messenger · email</small>"]
  S1["SW1 · Classifier<br/><small>AI · P1-P4 · sentiment · PII mask</small>"]
  S2["SW2 · Answer draft<br/><small>KB retrieval + AI</small>"]
  S3["SW3 · SLA engine<br/><small>rules · team · ladder</small>"]
  S4["Auto-reply<br/><small>confident + low risk</small>"]
  S5["Agent queue<br/><small>review the draft</small>"]
  S6["Manager alert<br/><small>P1 / angry / churn</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
```

## Workflows (4)

| Workflow | What it does |
|---|---|
| Main · Ticket intake (public form) | Accepts the message, rate-limits, calls the three sub-workflows and shows the ticket, draft and escalation path. |
| SW1 · Classify + mask PII | Free LLM labels language, category, priority P1-P4, sentiment and churn risk, and returns a masked copy for storage. |
| SW2 · Knowledge-base answer | Keyword retrieval over approved articles, then an answer that cites article ids and reports its confidence. |
| SW3 · SLA + escalation | Deterministic SLA targets, team routing and an escalation ladder; auto-send only when confident and low risk. |

## Try the demo

1. Write a sample complaint or question as a customer, in Bangla or English.
2. Try an angry message about a damaged product, then a calm delivery question.
3. Compare priority, SLA and whether the reply is sent automatically.

## What it changes

- Urgent and angry tickets jump the queue automatically
- Agents start from a cited draft instead of a blank reply
- Personal data is masked before it is stored
- Managers are alerted the moment a P1 or churn risk arrives

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `whisper-large-v3-turbo` on Groq and `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order** (sub-workflows first, main last):
   - `workflows/sub-1-classify-intent-priority-sentiment-language.json` — CS4 · Triage · 1 Classify (intent, priority, sentiment, language)
   - `workflows/sub-2-knowledge-base-answer-draft.json` — CS4 · Triage · 2 Knowledge base answer draft
   - `workflows/sub-3-sla-escalation-rules.json` — CS4 · Triage · 3 SLA + escalation rules
   - `workflows/main-support-triage-escalation.json` — CASE 4 · Customer Support Triage & Escalation (public demo · main)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow (n8n gives imported workflows new ids).
5. Publish/activate the sub-workflows, then the main workflow, and open the form URL n8n shows on the trigger node.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Can it plug into my helpdesk?**  
Yes: Freshdesk, Zendesk, Help Scout, HubSpot or a shared Gmail inbox, plus WhatsApp and Messenger.

**Will the AI send wrong answers to customers?**  
Only confident, low-risk answers grounded in your knowledge base are sent automatically; everything else waits for an agent.

**Does it understand Bangla?**  
Yes. It detects Bangla, English or mixed messages and replies in the customer's language.

**How are SLAs defined?**  
In a small rules table: response and resolution targets per priority, team per category and who is alerted at each step.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real CRM, courier, payment or accounting systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
