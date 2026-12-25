# Alex — HR & IT Helpdesk Agent

A basic working sample AI agent named **Alex** that handles common HR and IT helpdesk requests through chat and voice.

Built by **Vivek R** as a sample prototype for an AI Engineer Internship assignment. All employee/company data shown is **sample/demo data only**.

## Features

### HR
- Leave balance enquiry
- Apply leave (creates an HR ticket)
- Holiday list
- Payslip / salary date guidance
- Onboarding document checklist
- HR policy FAQ (WFH, attendance, probation, notice period)

### IT
- Password reset guidance
- VPN / Wi-Fi troubleshooting
- Laptop / software / access requests (creates an IT ticket)
- Ticket creation with ticket ID (e.g. `ALX-1001`)
- Ticket status tracking
- Escalation to a human agent

### Agent experience
- Chat UI with quick-action chips
- Voice input using the Web Speech API (`SpeechRecognition`)
- Voice output using `speechSynthesis`
- Keyword-scored intent detection
- Ticket list panel that updates live
- Single-page app: HTML/CSS/JavaScript, no build step, no backend

## How to run

Open `index.html` in Chrome, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Voice input works best in Chrome and may require microphone permission. If opening as a local file blocks the microphone, use the local server above or deploy to GitHub Pages / Vercel.

## Architecture

```text
User (text / voice)
        │
        ▼
Chat UI + Web Speech API
        │
        ▼
Intent detection (keyword scoring)
        │
        ├── HR intents: leave, holidays, payslip, onboarding, policy
        ├── IT intents: password, VPN/Wi-Fi, laptop/software
        └── Ticket engine: create ticket, status, escalation
        │
        ▼
Text reply + spoken reply (speechSynthesis)
```

Inspired by common open-source helpdesk-agent patterns (intent routing, ticket creation, escalation, voice interface). This is an original basic implementation, not copied code.

## Future scope
- Connect a real LLM API for open-ended answers
- HRMS/ITSM integration (leave system, ticketing tool)
- Authentication and role-based access
- Database-backed tickets and audit logs
- Slack/Teams/WhatsApp channels

## Loom demo script (under 5 minutes)

1. **Intro (30s):** “Hi, I’m Vivek R. This is Alex, my HR & IT helpdesk agent prototype. It handles common employee HR and IT requests through chat and voice, and creates trackable tickets.”
2. **HR flow (60s):** Click **What is my leave balance?**, then **Apply leave**. Show the ticket ID and ticket panel updating.
3. **Voice exchange (45s):** Tap **🎤 Voice** and say: “Show holidays.” Let Alex reply in text and voice. This is the required voice exchange.
4. **IT flow (60s):** Click **VPN not working**, then **Create ticket for VPN**. Show the new IT ticket.
5. **Tracking + escalation (45s):** Click **Ticket status**, then **Talk to human** to show escalation ticket creation.
6. **Close (30s):** “Alex uses intent detection, quick actions, voice input/output, and a ticket engine. Next steps are LLM integration, HRMS/ITSM APIs, authentication, and database-backed tickets. Thank you.”

Total: about 4 minutes 30 seconds.
