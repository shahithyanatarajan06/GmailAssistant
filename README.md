🤖 AI Customer Support Assistant (n8n + Groq LLM)

A Human-in-the-Loop AI customer support automation built using n8n (self-hosted) and Groq LLM (Llama 3.1).

This workflow automatically drafts support replies using AI but requires human approval before sending — combining automation with responsible AI control.

🚀 What This Project Does

When a new email is received:
📩 Gmail Trigger detects incoming enquiry
🧹 Email content is cleaned and structured
🤖 Groq LLM generates a professional reply draft
📬 Draft is emailed to admin for approval
⏸ Workflow pauses using a Wait node
🔗 Admin clicks approval link (Webhook)
✅ Final email is sent to the customer

🧠 Architecture Overview

Gmail Trigger
    ↓
Prepare Email Data
    ↓
Groq AI Draft (HTTP Request)
    ↓
Edit Fields
    ↓
Send Approval Email
    ↓
Wait For Approval
    ↑
Approval Webhook
    ↓
Send Final Reply


🛠 Tech Stack

n8n (Self-Hosted on Hostinger)
Gmail Trigger & Send Nodes
Groq API (Llama-3.1-8b-instant)
HTTP Request Node
Wait Node (Human-in-the-loop control)
Webhook Node (Resume execution)


🔑 Key Concepts Implemented

Human-in-the-loop AI workflow
Webhook-based execution resume
Wait node state management
Production vs Test webhook behavior
LLM integration via REST API
Self-hosted automation deployment


🔒 Human-in-the-Loop Logic

The workflow uses:
Wait Node → Pauses execution
Webhook Node → Resumes execution upon approval
Production webhooks require the workflow to be Published.


🧪 How to Test
Test Mode
Click "Execute Workflow"
Send a new email
Use /webhook-test/approve URL to resume
Production Mode
Publish workflow
Send real email
Click production webhook URL


📌 Why This Project Matters
AI should assist — not replace — humans.
This workflow demonstrates:
Responsible AI deployment
Controlled automation
Scalable approval systems
Real-world AI integration


🔮 Future Improvements
Auto-approve low-risk emails
Sentiment analysis before drafting
FAQ knowledge base integration
Logging to Google Sheets or Database
Multi-agent architecture


📎 Deployment Notes
Requires Gmail OAuth credentials
Requires Groq API key
Requires public HTTPS domain for webhooks
Works on self-hosted n8n instance

📢 Connect
If you're experimenting with AI workflows, n8n automation, or LLM integrations — let’s connect.
