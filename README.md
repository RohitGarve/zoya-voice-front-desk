# Zoya — AI Voice Front Desk & Table Reservation System (Brew Theory)

An end-to-end AI voice reservation backend that answers incoming calls, checks real-time table availability, books reservations across Google Workspace, and schedules automated pre-visit reminders — self-hosted at zero cloud infrastructure cost.

## Business Problem
Small restaurants and cafés lose bookings during peak hours when staff cannot answer calls. Manual logging across notebooks, calendars, and emails leads to double-bookings, missed confirmations, and no-shows.

## Solution Overview
**Zoya** acts as a 24/7 AI front desk:
- **Voice Interface:** Vapi AI captures natural-language booking requests (guest name, email, party size, date, time, occasion).
- **Local Self-Hosted Backend:** n8n running inside Docker (with persistent volume `n8n_data`), exposed securely to Vapi via a Cloudflare Quick Tunnel (`cloudflared`).
- **Deterministic Business Logic:** Custom JavaScript node checks existing bookings, matches table capacity and occasion tags (e.g., Birthday, Anniversary, Outdoor Deck), and formats a structured 17-field booking record.
- **Closed-Loop Workspace Automation:** Logs the reservation in Google Sheets, creates a Google Calendar event, sends a confirmation email + owner alert via Gmail, and writes both direct resource URLs back to the sheet.
- **Automated Reminders:** Calculates a `-1 hour` reminder timestamp and pauses execution inside n8n's `Wait` node until it is time to dispatch the follow-up email.

## Architecture
```mermaid
flowchart LR
    A[Caller] -->|Voice Call| B[Vapi AI Agent - Zoya]
    B -->|POST JSON| C[Cloudflare Quick Tunnel]
    C -->|Port 5678| D[Docker n8n Backend]

    subgraph Core["n8n Orchestration"]
        D --> E[Look at Bookings]
        E --> F[Find or Book a Table]
        F --> G[Add Human Touch and Tell Zoya]
        G --> H{New Booking?}
    end

    H -->|No - Check Only| Z[Return Availability]
    H -->|Yes - Book| I[Add to Bookings Sheet]
    I --> J[Put on Google Calendar]
    J --> K[Build and Send Confirmation]
    K --> L[Mark Confirmed]
    L --> M{Reminder Later?}
    M -->|Future Slot| N[Wait Until Reminder]
    N --> O[Build and Send Reminder]
```

## Tech Stack
- **Voice AI:** Vapi (Tool-calling webhook integration)
- **Orchestration:** n8n (Self-hosted on Docker Desktop, Windows)
- **Networking / Ingress:** Cloudflare Quick Tunnel (`cloudflared`, QUIC)
- **Data & Comms:** Google Sheets, Google Calendar, Gmail API
- **Logic:** JavaScript (n8n Code nodes)

## Key Engineering & Debugging Highlights (Real-World Integration Challenges)
1. **Local Ingress & Public Address Validation:** Diagnosed Vapi's public-address restriction by exposing `localhost:5678` via Cloudflare Quick Tunnel and verifying live `POST` delivery against n8n's webhook path (`/webhook/brew-desk`).
2. **Draft vs. Published Version Drift:** Identified that live webhook executions were running an older published version while edits sat in the draft editor; resolved by verifying execution IDs and publishing changes explicitly.
3. **Conditional Branching & Payload Parsing:** Traced why bookings halted at the `New Booking?` IF node (`mode: "check"` vs. `"book"`). Isolated the decision expression (`(/book/.test(tool) || (a.email && a.name)) ? doBook() : doCheck()`), forced execution to validate downstream integrations end-to-end, then restored the guard condition.
4. **Schema Mapping & Two-Phase Sheet Updates:** Resolved `Add to Bookings Sheet` mapping errors by switching from `Map Automatically` to explicit manual mapping across all 17 structured fields, intentionally leaving `Email Link` and `Calendar Link` blank for the downstream `Mark Confirmed` node to backfill post-creation.
5. **Stateful Timer Handling:** Verified that `Wait Until Reminder` holds executions in a paused `Waiting` state until 1 hour prior to the reservation, confirming idempotent cleanup without rolling back completed bookings.

## Production Roadmap (AWS Evolution)
To move from a local portfolio demo to a production deployment:
- Replace Cloudflare Quick Tunnel with a containerized n8n deployment on **AWS ECS/EC2** behind an **Application Load Balancer** with a fixed custom domain and TLS.
- Migrate reservation storage from Google Sheets to **PostgreSQL / DynamoDB** to prevent race conditions under concurrent calls.
- Add webhook signature verification, retry/dead-letter queues, and structured logging (CloudWatch).

## Live Proof & Output
![Zoya Workflow Overview](./Workflow.png)
![Live Execution Run](./Execution.png)
![Bookings Sheet Output](./booking-sheet.png)

## Demo
- *(Add a 2-minute Loom / YouTube link showing a live call, the n8n green execution path, and the populated Sheet row with Calendar + Gmail links.)*
