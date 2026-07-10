# 🚀 AI Automation Workflows with n8n

A collection of production-ready AI automation workflows built using **n8n**, **LLMs**, **OpenAI**, **Groq**, **Ollama**, **Gmail**, **Google Sheets**, **Telegram**, **Pinecone**, and **Vector Search**.

These projects demonstrate practical AI automation, multi-agent orchestration, workflow engineering, API integrations, and business process automation.

---

# 📌 Projects Included

- 📰 AI Signal — Multi-Agent Editorial System
- 📧 AI Customer Support Email Agent
- 🎯 AI Interview Coach — Question Generator
- 📊 AI Interview Coach — Answer Scorer

---

# 📰 1. AI Signal — Editorial Agent System

A complete multi-agent AI editorial pipeline that researches AI news, filters hype, rewrites content, applies editorial quality checks, and produces publication-ready newsletters.

## Workflow

![AI Signal Workflow](images/ai-signal-workflow.png)

---

## Features

- Fetches latest AI news automatically
- RSS parsing
- AI research agent
- Topic scoring
- Editorial filtering
- Persona adaptation
- Draft generation
- Trust verification
- Anti-slop rewriting
- Premium editorial polishing
- Beehiiv Markdown generation
- Final editorial package generation

---

## AI Agents

The workflow uses multiple specialized AI agents.

### Research Agent

- Reads AI news
- Extracts key insights
- Detects hype
- Scores usefulness
- Evaluates practical applications

---

### Topic Scoring Agent

Scores every article based on:

- Novelty
- Practicality
- Clarity
- Usefulness
- Anti-hype score

Rejects weak content before expensive AI models are used.

---

### Persona Adaptation Agent

Adapts every article for three audience personas:

- Maya
- Jordan
- Alex

This creates highly personalized newsletter content.

---

### Draft Writer Agent

Generates:

- Subject line
- Newsletter body
- Practical examples
- Actionable workflows
- Power-user notes

---

### Trust Check Agent

Adds:

- Hallucination warnings
- Verification steps
- AI limitations
- Confidence checks

---

### Anti-Slop Agent

Removes:

- Generic AI writing
- Buzzwords
- Marketing language
- Low-quality AI phrasing

---

### Final Editorial Polish Agent

Improves:

- Flow
- Tone
- Readability
- Consistency

---

## Tech Stack

- n8n
- Ollama
- Groq
- OpenAI
- JavaScript
- RSS
- Beehiiv Markdown
- Multi-Agent Architecture

---

# 📧 2. AI Customer Support Email Agent

An AI-powered customer support assistant that automatically classifies emails, drafts professional replies, stores customer information, and notifies support teams.

## Workflow

![Customer Support Workflow](images/customer-support-workflow.png)

---

## Features

- Gmail Trigger
- Email classification
- Customer support detection
- AI response generation
- Draft email creation
- Google Sheets logging
- Telegram notifications
- Optional RAG using Pinecone
- Ollama local models

---

## Workflow Process

Incoming Email

↓

AI Classifier

↓

Customer Support?

↓

YES

- Generate professional response
- Create Gmail Draft
- Save customer info
- Notify Telegram

↓

NO

- Log as non-support
- Notify Telegram

---

## Optional RAG Support

The workflow includes a Vector Store section.

It can:

- Search customer support documentation
- Retrieve policies
- Answer based on company knowledge
- Reduce hallucinations

---

## Tech Stack

- n8n
- Gmail API
- Google Sheets
- Telegram
- Ollama
- Pinecone
- Vector Search
- Embeddings

---

# 🎯 3. AI Interview Coach — Question Generator

Generates personalized interview questions directly from a candidate's resume.

## Workflow

![Interview Question Generator](images/interview-question-generator.png)

---

## Features

- Resume upload
- AI resume analysis
- Personalized interview questions
- JSON API response
- Webhook endpoint
- Easy frontend integration

---

## Workflow

Resume

↓

Webhook

↓

OpenAI

↓

Generate Questions

↓

JSON Response

---

## Example Use Cases

- HR Platforms
- Interview Preparation Apps
- Career Coaching
- ATS Systems
- Resume Analysis Tools

---

## Tech Stack

- n8n
- OpenAI
- Webhooks
- JSON

---

# 📊 4. AI Interview Coach — Answer Scorer

Automatically evaluates candidate interview answers using AI.

## Workflow

![Answer Scorer](images/interview-answer-scorer.png)

---

## Features

- Receives interview answers
- AI scoring
- Feedback generation
- JSON response
- Easy API integration

---

## Workflow

Candidate Answers

↓

Webhook

↓

OpenAI

↓

Score Answers

↓

JSON Response

---

## Possible Evaluation Criteria

- Communication
- Technical Accuracy
- Confidence
- Completeness
- Relevance
- Overall Score

---

## Tech Stack

- n8n
- OpenAI
- Webhooks
- JSON

---

# ⚙ Technologies Used

- n8n
- OpenAI
- Ollama
- Groq
- Pinecone
- Gmail API
- Google Sheets
- Telegram API
- Vector Databases
- JavaScript
- REST APIs
- JSON
- Webhooks

---

# Folder Structure

```
.
├── README.md
├── images
│   ├── ai-signal-workflow.png
│   ├── customer-support-workflow.png
│   ├── interview-question-generator.png
│   └── interview-answer-scorer.png
│
├── AI Signal — Editorial Agent System.json
├── Customer Support Email Agent.json
├── AI Interview Coach - Question Generator.json
└── AI Interview Coach - Answer Scorer.json
```

---

# Import into n8n

1. Clone this repository

```
git clone https://github.com/yourusername/n8n-ai-workflows.git
```

2. Open n8n

3. Click

```
Import Workflow
```

4. Select any JSON workflow.

5. Configure your credentials:

- OpenAI
- Ollama
- Groq
- Gmail
- Google Sheets
- Telegram
- Pinecone (optional)

6. Execute the workflow.

---

# Future Improvements

- LangGraph Integration
- Memory Support
- Multi-modal AI
- Voice Agents
- Slack Integration
- Discord Integration
- WhatsApp Support
- Supabase Logging
- Docker Deployment
- MCP Integration

---

# Why I Built These

These workflows were created to explore real-world AI automation using modern LLM orchestration techniques.

The focus was on solving practical business problems through:

- Multi-agent AI systems
- Workflow automation
- API integrations
- Retrieval-Augmented Generation (RAG)
- Local LLM deployment
- AI-powered business operations

---

# Connect With Me

**Raghav Deedwaniya**

LinkedIn: https://linkedin.com/in/YOUR-LINKEDIN

Portfolio: https://YOUR-PORTFOLIO

GitHub: https://github.com/YOUR-USERNAME

---

⭐ If you found these workflows useful, consider giving this repository a star!
