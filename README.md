# Alex — Virtual HR & IT Helpdesk Agent

A basic working sample AI agent named **Alex** that acts like a virtual HR of the company plus an IT helpdesk, through chat and voice. Alex does the boring, repetitive bits online — applications, first-sweep resume shortlisting, verification checklists, automation links, interview scheduling, HR/IT tickets — while **humans make the final decisions**.

Built by **Vivek R** as a sample prototype for an AI Engineer Internship assignment. All employee/candidate/company data shown is **sample/demo data only**. No real emails are sent and no real API keys are used.

## Features

### Recruitment (virtual HR)
- **Apply for internship/job online:** guided chat flow — role selection (AI Engineer Intern, Full Stack Intern, Data Analyst Intern), name, email, skills — creates an application ID (e.g. `APP-5001`)
- **Resume shortlisting (first sweep):** skill keyword matching against role requirements, match score %, shortlisted / not shortlisted with matched + missing skills and reasons. Demo with built-in sample resumes, or paste your own: `Shortlist my resume: Python, SQL, API...`. Agent does the first sweep; a human makes the final call
- **Applicant verification checklist:** email, government ID, education — with status per item (simulated)
- **Automation / next-step link:** simulated assessment link generation and sending step
- **Interview scheduling:** pick from sample online slots, creates an interview confirmation ticket
- Applications panel that updates live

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
- Keyword-scored intent detection + guided multi-step flows
- Ticket and application panels that update live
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
Candidate / Employee (text / voice)
        │
        ▼
Chat UI + Web Speech API
        │
        ▼
Intent detection + guided flows
        │
        ├── Recruitment: apply → resume shortlist (keyword score)
        │                → verification checklist → automation link
        │                → interview scheduling
        ├── HR intents: leave, holidays, payslip, onboarding, policy
        ├── IT intents: password, VPN/Wi-Fi, laptop/software
        └── Ticket engine: create ticket, status, escalation
        │
        ▼
Text reply + spoken reply (speechSynthesis)
Human HR/IT makes final decisions
```

Inspired by common open-source helpdesk/recruitment-agent patterns (intent routing, screening, ticket creation, escalation, voice interface). This is an original basic implementation, not copied code.

## Where real APIs / datasets plug in (future scope)
- **Resume parsing / shortlisting APIs** (e.g. resume-parser or ATS APIs) would replace the demo keyword matcher in `scoreResume()` — parse PDF/DOCX resumes into skills/experience, then score against the job description. API keys would live in a backend environment variable, never in this front-end file
- **Datasets** of labelled resumes/job descriptions could train or evaluate a shortlisting model (precision/recall, bias checks) before any real use
- Connect a real LLM API for open-ended answers and resume summarisation
- ATS/HRMS/ITSM integration (applications, leave system, ticketing tool), real email/calendar invites for automation links and interviews
- Authentication, role-based access, database-backed applications/tickets and audit logs
- Slack/Teams/WhatsApp channels

## Loom demo script (under 5 minutes)

1. **Intro (25s):** “Hi, I’m Vivek R. This is Alex, my virtual HR and IT helpdesk agent. Alex does the repetitive bits online — applications, resume shortlisting, verification, interview scheduling — and humans make the final decisions.”
2. **Apply + shortlist (70s):** Click **Apply for internship**, pick **AI Engineer Intern**, type a sample name/email/skills. Show application ID, resume score %, shortlisted result with matched/missing skills. Mention: agent does the first sweep, human decides.
3. **Verify + automation link + interview (60s):** Click **Verify applicant** (checklist), **Send automation link** (simulated assessment link), **Schedule interview** and pick slot 1. Show application panel updating.
4. **Voice exchange (40s):** Tap **🎤 Voice** and say: “Show holidays.” Let Alex reply in text and voice. This is the required voice exchange.
5. **HR/IT helpdesk (50s):** Click **What is my leave balance?**, then **VPN not working**, then **Create ticket for VPN**. Show the ticket panel.
6. **Close (25s):** “Alex uses intent detection, guided flows, keyword resume scoring, voice input/output, and a ticket engine. Next steps: resume-parsing APIs, ATS/HRMS integration, authentication, and database-backed records. Thank you.”

Total: about 4 minutes 30 seconds.
