# Xiarch Agent — Architecture

How the Autonomous SOC Security Agent is put together.

## Diagram

```mermaid
flowchart TD
    User["User\n(submits a security alert\nin the browser)"]
    Flask["Flask app\napp.py\n(web dashboard)"]
    Agent["Agent\nagent.py\n(investigate_alert)"]
    Gemini["Gemini AI\n(gemini-3.5-flash-lite)\nreasons and picks tools"]
    Tools["Python tools\ntools/\nlookup_ip + analyze_login_logs"]
    DB["Simulated databases\n(sample IPs and login logs)"]
    Report["Investigation report\n(shown on the dashboard)"]

    User --> Flask
    Flask --> Agent
    Agent --> Gemini
    Gemini -->|"function call:\nlookup_ip / analyze_login_logs"| Tools
    Tools --> DB
    Tools -->|"tool result"| Gemini
    Gemini -->|"final answer"| Agent
    Agent --> Report
    Report --> User
```

## How it works, step by step

1. **User submits an alert** — for example "multiple failed logins for admin from 185.220.101.1". The Flask dashboard (`app.py`) takes the text from the form.
2. **Flask hands it to the agent** — `app.py` calls `investigate_alert(alert)` in `agent.py` and shows whatever the agent prints.
3. **Gemini reasons** — the agent sends the alert to Gemini (`gemini-3.5-flash-lite`) with a list of tools it is allowed to use. Gemini decides which tool would help and calls it.
4. **Python runs the tool** — the tools are plain Python functions in `tools/`:
   - `lookup_ip` checks a sample IP database and returns country, risk level, and category.
   - `analyze_login_logs` looks at sample login events and counts failed attempts for a username.
5. **The tool result goes back to Gemini** — Gemini reads the evidence and either calls another tool (up to 5 turns) or writes the final report.
6. **The report is shown** — risk assessment, evidence, uncertainties, and defensive actions, on the Flask dashboard.

## Each part, in simple words

| Part | File | What it does |
|---|---|---|
| Web dashboard | `app.py` | The page in the browser. Takes the alert, shows the report. Nothing else. |
| Agent loop | `agent.py` | Talks to Gemini, runs the tools Gemini picks, stops after 5 turns or when Gemini gives a final answer. Retries if Gemini is busy (503). |
| Gemini AI | Google Gemini API | The "brain". It reads the alert, picks tools, and writes the report. Needs a `GEMINI_API_KEY` in `.env`. |
| IP lookup tool | `tools/ip_lookup.py` | A small sample database of IPs. Returns what is known about an IP. |
| Log analyzer tool | `tools/log_analyzer.py` | A small sample list of login events. Counts failed logins for a username. |
| Simulated data | inside the tools | The IP and login data is made up for this project. No real threat feed is connected, and the agent cannot block anything — it only investigates and reports. |

## Important limits (honest ones)

- The IP and login data is simulated — the report says so, and the agent is told not to invent facts.
- The agent is read-only: it never blocks an IP or changes a system.
- The risk assessment is advisory. A human still has to review it.
- If Gemini is down, the investigation fails — the dashboard shows the error instead of a fake report.

## What I learned

- An AI agent is a loop, not one prompt: ask the model, run a tool, give the result back, repeat.
- Function calling is how the model asks for real data instead of guessing.
- The hardest part is not the model — it is making sure the tools only return true, checked data, so the final report is honest.
