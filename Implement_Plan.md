AI Voice Recovery Platform
Technical Implementation Document
Version: 1.0
Prepared for: Engineering & Product Team
Classification: Internal

Table of Contents
Executive Summary
Problem Statement & Objectives
High-Level Architecture
System Components
Data Flow & Process Architecture
ElevenLabs Integration
Twilio Integration
Journey API Integration
Agent Dashboard
Analytics Layer
Tech Stack
Infrastructure & Deployment
Security & Compliance
Phased Delivery Plan
Team Ownership
Risks & Mitigations
Appendix — API Reference
1. Executive Summary
This document describes the full technical architecture and implementation plan for an AI-first lead recovery system built on top of the existing comparison platform (Energy, Broadband, Mobile, PH&L, Credit Cards).

The system replaces the current manual Vicidial agent workflow for dropped leads with an automated AI voice agent powered by ElevenLabs Conversational AI, Claude (via ElevenLabs), and Twilio. When a customer drops off mid-journey, the AI autonomously calls them back, continues the customer journey by collecting missing information in natural conversation, and submits the completed journey directly to the platform API — with a warm handoff to a human agent when needed.

A real-time Agent Dashboard and Analytics Layer provide full operational visibility.

Expected outcomes: - 60–70% contact rate on dropped leads (vs ~35% current manual rate) - 13pp uplift in conversion rate vs human-only baseline - Escalation rate target below 15% - Full journey completion without agent involvement in ~89% of recovered calls

2. Problem Statement & Objectives
Current State
Customers drop off at various stages of the comparison journey (plan listing, PII capture, provider details, submission)
Dropped leads are picked up by a Vicidial dialer and routed to manual agents
Agents use predefined scripts and a journey continuation link to complete the journey on the customer's behalf
Manual process is slow, expensive, inconsistent across agents, and limited to voice only
Objectives
#	Objective
1	Automate outbound recovery across Voice, SMS, WhatsApp, and Email
2	Replace manual journey completion with AI-driven conversational data collection
3	Write captured data directly to the Journey API in real time
4	Maintain human fallback for complex, frustrated, or vulnerable customers
5	Provide agents with full call context on escalation — no cold transfers
6	Deliver operational analytics across all recovery metrics
3. High-Level Architecture
┌──────────────────────────────────────────────────────────────────────┐
│                        COMPARISON PLATFORM                            │
│           (Energy / Broadband / Mobile / PH&L / CC)                  │
└──────────────────────────────┬───────────────────────────────────────┘
                               │ Drop-off webhook
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     ORCHESTRATION LAYER                               │
│                                                                       │
│   Node.js Backend (Express)    +    Redis (BullMQ Job Queue)         │
│                                                                       │
│   • Drop-off deduplication                                            │
│   • Journey context builder                                           │
│   • Channel waterfall scheduler                                       │
│   • Audit trail writer                                                │
└──────┬─────────────────────────────────────────────────────┬─────────┘
       │ Outbound call                                        │ SMS / WA / Email
       ▼                                                      ▼
┌─────────────────────┐                          ┌───────────────────────┐
│    TWILIO VOICE      │                          │  TWILIO MESSAGING +   │
│                      │                          │  SENDGRID EMAIL       │
│  Outbound dialler   │                          │                       │
│  AMD detection      │                          │  SMS fallback         │
│  TwiML WebSocket    │                          │  WhatsApp fallback    │
│  Warm transfer      │                          │  Email fallback       │
└──────────┬──────────┘                          └───────────────────────┘
           │ WebSocket audio stream
           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  ELEVENLABS CONVERSATIONAL AI                         │
│                                                                       │
│   STT (Deepgram, built-in)  →  LLM (Claude 3.5 Sonnet)  →  TTS     │
│                                                                       │
│   • Cloned branded voice                                             │
│   • Per-vertical system prompts                                      │
│   • Dynamic context injection per call                               │
│   • Tool calls: save_field / submit_journey / escalate / callback    │
└──────┬──────────────────────────────────────────────────────────────┘
       │ Tool call webhooks
       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      JOURNEY API (Existing)                           │
│                                                                       │
│   GET  /journey/:id          Read current state + captured fields    │
│   PATCH /journey/:id         Write field in real time                │
│   POST /journey/:id/submit   Final submission                        │
│   GET  /plans/:id            Plan details for AI context             │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ On conversion
                               ▼
┌──────────────────┐    ┌──────────────────────────────────────────────┐
│   CRM PLATFORM   │    │         AGENT DASHBOARD + ANALYTICS          │
│                  │    │                                               │
│  Lead status     │    │  Live escalation queue (WebSocket)           │
│  Conversion log  │    │  AI transcript + journey state               │
│  Revenue data    │    │  Click-to-complete form                      │
│                  │    │  Call recording playback                     │
│                  │    │  Full analytics across all KPIs              │
└──────────────────┘    └──────────────────────────────────────────────┘
4. System Components
4.1 Orchestration Service
Technology: Node.js (Express) + BullMQ + Redis
Responsibility: Central nervous system of the platform. Receives drop-off events, deduplicates leads, builds AI context from the Journey API, and schedules outreach jobs across channels.

Module	Purpose
webhook.js	Receives drop-off events from the platform. Deduplicates via Redis. Enqueues recovery jobs.
context-builder.js	Fetches journey state and plan data. Computes missing fields. Shapes context for AI.
lead-processor.js	BullMQ worker. Executes the channel waterfall. Orchestrates all outreach attempts.
retry-manager.js	Tracks attempt counts. Enforces cooldowns. Marks leads cold after final attempt.
audit.js	Writes immutable event log to Redis per lead. Source of truth for analytics.
4.2 Voice AI Layer
Technology: ElevenLabs Conversational AI + Twilio Voice
Responsibility: Conducts the outbound recovery call. Collects missing journey fields via natural conversation. Writes data to the Journey API in real time via tool calls.

Module	Purpose
call-manager.js	Initiates Twilio outbound calls. Caches context. Registers status callbacks.
twiml-handler.js	Generates TwiML that bridges Twilio audio stream to ElevenLabs WebSocket.
signed-url.js	Generates per-call signed URLs with dynamic variable injection for context.
amd-handler.js	Detects voicemail. Hangs up and accelerates SMS fallback.
agent-factory.js	Creates and manages one ElevenLabs agent per vertical (one-time setup).
voice-clone.js	Clones branded voice from audio samples. Validates output.
4.3 Prompt Engine
Technology: Structured JavaScript template functions
Responsibility: Provides vertical-specific, stage-aware system prompts that drive AI conversation behaviour. Each prompt includes a call script, natural field phrasing, objection handling, compliance disclosures, and escalation rules.

Prompt	Vertical	Key Compliance Note
energy.js	Energy switching	Standard — no special disclosure
broadband.js	Broadband switching	Contract end date sensitivity
mobile.js	Mobile + SIM	Soft credit check disclosure required
phl.js	Property, Home & Life	Claims accuracy declaration required
cc.js	Credit Cards	Hard credit check disclosure required
base.js	All verticals	Shared rules, escalation triggers, cross-sell logic
4.4 Journey Integration Layer
Technology: REST API calls to existing platform
Responsibility: Reads and writes journey data in real time during calls. Handles submission and CRM sync.

Module	Purpose
field-writer.js	PATCH endpoint — writes one field immediately after customer confirms it
submitter.js	Pre-submission validation, final POST, CRM sync, Redis conversion flag
context-builder.js	Pre-call GET to build AI context — reads captured data and computes missing fields
4.5 Multi-Channel Fallback
Technology: Twilio Messaging + Meta WhatsApp Cloud API + SendGrid
Responsibility: Reaches customers who do not answer the AI voice call through progressive channel fallback.

Channel	Trigger	Message Type
SMS	T+60min after no-answer	Continuation link + AI chat option
WhatsApp	T+3hr after SMS	Rich message with plan summary
Email	T+24hr after WhatsApp	Dynamic template with plan details
Final Voice	T+48hr	Third and final outbound call attempt
4.6 Agent Dashboard
Technology: React (deployable as Next.js) + WebSocket
Responsibility: Gives human agents everything they need the moment a call is transferred to them. Zero cold-transfer — agent sees full context before they speak.

Feature	Detail
Live escalation queue	WebSocket push — new escalations appear instantly without refresh
AI transcript	Full turn-by-turn conversation log from the AI call
Journey state	Fields captured by AI (read-only) vs fields still missing (editable)
Sentiment + reason	Why the AI escalated — frustrated / confused / requested / compliance
Suggested opener	Pre-written first sentence referencing what the AI already collected
Click-to-complete form	Agent fills missing fields, submits journey directly from dashboard
Call recording	Playback of AI call audio fetched from Twilio Recordings API
4.7 Analytics Layer
Technology: Redis audit trail + aggregator service + Recharts
Responsibility: Real-time and historical performance reporting across all recovery metrics. Reads from the audit trail — no separate data pipeline.

Metric	Source
Contact rate per channel	call_answered + sms_replied audit events
Conversion rate per vertical	journey_submitted events grouped by vertical
Escalation rate + reasons	escalated_to_human events with sentiment field
Drop-off stage heatmap	dropoff events vs journey_submitted grouped by stage
Agent vs AI performance	Source field on journey_submitted events
Revenue recovered	Conversions × configured average order value per vertical
5. Data Flow & Process Architecture
5.1 Happy Path — AI Completes Journey
T+0       Customer drops off
           │
           ▼
T+0       Platform fires POST /webhook/dropoff
          { lead_id, vertical, stage, phone, plan_id }
           │
           ▼
T+0       Orchestrator deduplicates, caches lead data,
          enqueues voice job with 15-min delay
           │
           ▼
T+15m     Worker picks job → calls buildAIContext()
          → fetches journey + plan from Journey API
          → computes missing_fields[]
          → caches context in Redis
           │
           ▼
T+15m     Twilio initiates outbound call to customer
          → AMD runs in parallel (voicemail detection)
           │
           ▼
T+15m     Customer answers
          → Twilio hits /twiml/outbound
          → getSignedUrl() injects customer context as
            dynamic variables into ElevenLabs agent
          → WebSocket stream opens between Twilio and ElevenLabs
           │
           ▼
          ElevenLabs AI conversation begins
          → STT transcribes customer speech
          → Claude processes + generates response
          → TTS renders response in cloned brand voice
           │
           ▼ (per field confirmed)
          AI calls save_field tool webhook
          → PATCH /journey/:id with field + value
          → Audit entry written
           │
           ▼ (all fields collected + customer confirms summary)
          AI calls submit_journey tool webhook
          → Validation: all required fields present
          → POST /journey/:id/submit
          → Reference number returned to AI
          → AI reads reference number to customer
          → Cross-sell offered if applicable
           │
           ▼
          Redis: recovery:{lead_id} = 'converted'
          All pending channel jobs cancelled
          CRM sync triggered
5.2 Escalation Path — Human Takeover
          During AI call...
           │
           ▼
          Escalation trigger detected:
          • Customer says "speak to a person"
          • Frustrated sentiment × 2 signals
          • 3 failed clarification attempts
          • Compliance / vulnerability flag
           │
           ▼
          AI calls escalate_to_human tool webhook
          { journey_id, reason, sentiment }
           │
           ▼
          Backend simultaneously:
          ├── Fetches full journey state + transcript
          ├── Builds suggested agent opener
          ├── POSTs escalation context to CRM
          ├── Pushes to escalation_queue in Redis
          └── Broadcasts to Agent Dashboard via WebSocket
           │
           ▼
          Twilio warm transfer:
          AI says "Let me connect you with a specialist"
          → Call transferred to agent queue number
           │
           ▼
          Agent sees in dashboard (real-time):
          • Customer name + sentiment badge
          • Suggested opener pre-written
          • AI transcript (read-only)
          • Fields captured vs missing
          • Click-to-complete form
           │
           ▼
          Agent completes journey via form
          → POST /dashboard/complete/:id
          → Journey submitted
          → Audit + CRM updated
5.3 No-Answer Path — Channel Waterfall
T+15m     Outbound call → No answer / voicemail
           │
           ▼
T+15m     AMD detects voicemail → hangup
          OR call times out at 30s
           │
           ▼
T+25m     Outbound call attempt 2
           │
       ┌───┴──────────────┐
       │ Answered          │ No answer again
       ▼                   ▼
   Journey flow        T+60m → SMS sent
   (happy path)        T+3hr → WhatsApp sent
                       T+24hr → Email sent
                       T+48hr → Final call attempt 3
                           │
                           ▼
                       T+72hr → Lead marked cold
                       Redis: recovery:{id} = 'cold'
                       Archived in CRM
6. ElevenLabs Integration
6.1 Capabilities Used
Capability	Usage
Conversational AI Agent	Core call brain — handles full turn-taking conversation including STT, LLM, and TTS in one unified pipeline
Custom TTS Voice	All agent speech rendered in cloned brand voice using eleven_turbo_v2_5 model for lowest latency
Voice Cloning	One-time setup from brand voice audio samples. Output used as voice_id across all agents
6.2 Agent Architecture
One agent is created per vertical (5 total). Agents are long-lived — created once via setup:agents script, then referenced by ID on every call. Customer context is injected per-call via dynamic variables in the signed URL, not stored in the agent config. This keeps PII out of ElevenLabs permanently.

6.3 Tool Calls
The AI calls webhook endpoints on your backend during the live conversation:

Tool	Trigger	Endpoint
save_field	After each confirmed field answer	POST /journey/field
submit_journey	After customer confirms summary	POST /journey/submit
escalate_to_human	On any escalation trigger	POST /calls/escalate
schedule_callback	Customer says not a good time	POST /calls/callback
6.4 Audio Configuration
Setting	Value	Reason
Audio format	ulaw_8000	Matches Twilio phone audio format
TTS model	eleven_turbo_v2_5	Lowest latency for real-time phone
Streaming latency	4 (maximum)	Minimises perceived response delay
Turn timeout	8 seconds	Natural silence tolerance on phone calls
Temperature	0.35	Low = consistent, script-adherent behaviour
7. Twilio Integration
7.1 Capabilities Used
Outbound Voice Calls with Answering Machine Detection
TwiML Media Streams (WebSocket bridge to ElevenLabs)
Call Status Callbacks
Warm Call Transfer
SMS (outbound recovery messages)
WhatsApp Business (via Meta Cloud API)
7.2 Call Flow
Twilio initiates call
      ↓
Customer answers → Twilio requests TwiML from /twiml/outbound
      ↓
TwiML returns <Connect><Stream> pointing to ElevenLabs signed WebSocket URL
      ↓
Bidirectional audio stream: Twilio ↔ ElevenLabs (μ-law 8kHz)
      ↓
On escalation: backend calls Twilio REST API to update call TwiML mid-call
→ <Dial> redirects to agent queue number (warm transfer)
7.3 Answering Machine Detection
AMD runs asynchronously alongside the call. If voicemail is detected (machine_start, machine_end_beep, machine_end_silence) the backend silently hangs up via the Twilio REST API and accelerates the SMS fallback job to T+10min instead of waiting the full waterfall delay.

8. Journey API Integration
8.1 Required Endpoints
These four endpoints must be available on your existing platform. All use Bearer token authentication.

GET    /journey/:id
       Returns: { vertical, drop_stage, plan_id, pii, captured_data, ... }

PATCH  /journey/:id
       Body:    { captured_data: { field_name: value }, last_updated_by, last_updated_at }
       Returns: { success: true }

POST   /journey/:id/submit
       Body:    { submitted_by: "ai_voice_agent" }
       Returns: { reference, provider_instructions }

GET    /plans/:id
       Returns: { name, monthly_cost, provider_name, headline_benefit }
8.2 Field Writing Strategy
Fields are written one at a time, immediately after the customer confirms each answer. This means: - If a call drops mid-way, all confirmed fields are already saved - No data is lost even on partial calls - The AI never re-asks for fields already written

8.3 Required Fields Per Vertical
Vertical	Fields
Energy	address, postcode, current_supplier, meter_type, estimated_usage, payment_method, move_in_date
Broadband	address, postcode, current_provider, contract_end_date, usage_type, speed_requirement
Mobile	full_name, dob, current_network, pac_code, handset_preference, contract_length
PH&L	property_type, num_bedrooms, current_insurer, renewal_date, claims_history, property_value
Credit Card	full_name, dob, employment_status, annual_income, residential_status, years_at_address
9. Agent Dashboard
9.1 Architecture
React Frontend (Next.js)
        │
        ├── REST: GET /dashboard/queue          (initial queue load)
        ├── REST: GET /dashboard/escalation/:id (full call context)
        ├── REST: POST /dashboard/accept/:id    (accept call from queue)
        ├── REST: POST /dashboard/complete/:id  (submit journey via form)
        ├── REST: GET /dashboard/recording/:id  (Twilio recording URL)
        └── WebSocket: /ws/dashboard            (live queue push)

Node.js Backend
        │
        ├── Reads escalation context from Redis
        ├── Serves transcript from audit trail
        ├── Writes fields + submits via Journey API
        └── Pushes queue updates via WebSocket broadcast
9.2 Real-Time Queue
When the AI triggers escalation, pushEscalationToQueue() is called. This writes to Redis and immediately broadcasts the updated queue to all connected agent browser sessions via WebSocket. Agents see new escalations appear in real time without any page refresh.

9.3 Agent Context Payload
Everything the agent needs is assembled before the call arrives at their screen:

{
  "journey_id": "JRN-20481",
  "customer_name": "Sarah Mitchell",
  "phone": "+44 7700 900123",
  "vertical": "energy",
  "sentiment": "frustrated",
  "reason": "Confused about meter type",
  "agent_opener": "Hi Sarah, my colleague has already taken your address and postcode. I just need your meter type to get this sorted.",
  "journey_state": {
    "plan": { "name": "Octopus Agile", "price": "£89/mo", "benefit": "Save £340/yr" },
    "captured_data": { "address": "...", "postcode": "..." },
    "missing_fields": ["meter_type", "estimated_usage", "payment_method"]
  },
  "transcript": [ ... ]
}
10. Analytics Layer
10.1 Architecture
No separate data pipeline. The analytics aggregator reads directly from the Redis audit trail written throughout every call and channel touchpoint. Metrics are computed on demand.

Every system event writes to:
Redis → audit:{journey_id} (append-only list)

Analytics API reads all audit:{*} keys
→ filters by date range
→ aggregates into metric groups
→ returns structured JSON to dashboard
10.2 Metrics Definitions
Metric	Definition
Contact Rate	(calls answered / calls initiated) × 100
Conversion Rate	(journeys submitted / leads contacted) × 100
Escalation Rate	(escalated to human / leads contacted) × 100
AI Conversion Rate	(submitted by AI / leads contacted) × 100
Human Conversion Rate	(submitted by agent / escalated) × 100
Revenue Recovered	conversions × avg order value per vertical
Stage Recovery Rate	(submitted from stage X drops / total stage X drops) × 100
10.3 Average Order Values (Configure to Actuals)
Vertical	Default AOV Used
Energy	£340
Broadband	£240
Mobile	£180
PH&L	£420
Credit Card	£150
11. Tech Stack
Layer	Technology	Version
Runtime	Node.js	20+ LTS
Web framework	Express	4.x
Job queue	BullMQ	5.x
Cache / state	Redis	7.x
Voice AI	ElevenLabs Conversational AI	Latest
LLM (via EL)	Claude 3.5 Sonnet	claude-3-5-sonnet
STT (via EL)	Deepgram Nova	Built into EL
TTS	ElevenLabs turbo_v2_5	Latest
Telephony	Twilio Voice + Messaging	5.x SDK
Email	SendGrid	Dynamic Templates
Frontend	React + Recharts	18.x
Validation	Zod	3.x
Logging	Winston	3.x
Container	Docker + docker-compose	Latest
12. Infrastructure & Deployment
12.1 Services
Services:
  app:         Node.js backend (Express + workers)
  redis:       Redis 7 with AOF persistence (BullMQ + state)
  bull-board:  Queue monitoring dashboard (port 3001)
12.2 Environment Requirements
Node.js 20+ LTS
Redis 7 with appendonly yes (persistent queues survive restart)
Public HTTPS URL for Twilio webhooks and ElevenLabs tool call webhooks
Twilio number with Voice + SMS capabilities
WhatsApp Business number (via Twilio or Meta Cloud API)
ElevenLabs account with Conversational AI and Voice Cloning access
12.3 Scaling Considerations
BullMQ worker concurrency is set to 20 (handles 20 simultaneous lead jobs)
Each ElevenLabs agent supports concurrent calls — no per-call agent provisioning needed
Redis should be deployed with replica for production (Redis Sentinel or Redis Cloud)
Backend should be deployed with at least 2 instances behind a load balancer for WebSocket support (use sticky sessions or Redis-backed Socket.IO adapter)
13. Security & Compliance
13.1 Data Handling
Concern	Approach
PII in AI prompts	Injected per-call via signed URL dynamic variables — never stored in ElevenLabs agent config
Audit trail	Append-only Redis list per lead — tamper-evident, timestamped
Journey API auth	Bearer token, server-side only — never exposed to client
Call recordings	Stored in Twilio (encrypted at rest) — accessed via authenticated REST API
Redis TTLs	Lead data: 72hr. Active call: 1hr. Converted flag: 7 days
13.2 Compliance by Vertical
Vertical	Requirement	Implementation
Mobile	Soft credit check disclosure	Baked into mobile prompt — AI states before submission
PH&L	Claims accuracy declaration	AI asks customer to verbally confirm accuracy before submit
Credit Card	Hard credit check disclosure	AI states consent requirement — only proceeds on affirmative
All	GDPR / PECR consent	Assumes consent captured at original journey entry point
All	Vulnerable customer identification	Escalation triggers on confusion / distress signals
13.3 Escalation Safety Net
The following always result in immediate human transfer regardless of call stage: - Customer explicitly requests a human - Aggressive language detected - Customer mentions complaint or mis-selling - Safeguarding concern (confusion, distress, financial hardship mention) - Any regulatory concern the AI flags

14. Phased Delivery Plan
Phase 1 — Core Voice Recovery (Weeks 1–2)
Goal: AI can call a dropped Energy lead and complete the journey end-to-end.

[ ] Set up ElevenLabs account + clone brand voice (npm run setup:voice)
[ ] Create all 5 vertical agents (npm run setup:agents)
[ ] Implement drop-off webhook + Redis deduplication
[ ] Build Journey API integration (context builder + field writer + submitter)
[ ] Implement Twilio outbound call + TwiML WebSocket bridge
[ ] Implement escalation handler + warm transfer
[ ] Run 20 test calls on Energy vertical
[ ] Sign-off on voice quality + conversation flow
Deliverable: Live AI voice recovery on Energy leads

Phase 2 — Agent Dashboard (Week 3)
Goal: Human agents receive escalated calls with full context — no cold transfers.

[ ] Deploy React dashboard (Agent View)
[ ] Wire pushEscalationToQueue() into escalation route
[ ] Add WebSocket initWebSocket() to server.js
[ ] Test live queue update on escalation
[ ] Test click-to-complete form end-to-end
[ ] Test call recording playback
[ ] Agent UAT sign-off
Deliverable: Agents working from dashboard instead of Vicidial

Phase 3 — Multi-Channel Waterfall (Weeks 3–4)
Goal: Customers who don't answer are reached via SMS, WhatsApp, and email.

[ ] Configure Twilio SMS + AMD acceleration
[ ] Configure WhatsApp Business number
[ ] Build SendGrid dynamic templates per vertical (5 templates)
[ ] Test full waterfall sequence on a 50-lead cohort
[ ] Tune channel timing based on contact rate data
Deliverable: Full channel waterfall active across all verticals

Phase 4 — All Verticals + Analytics Dashboard (Week 4)
Goal: All 5 verticals live. Leadership has full analytics visibility.

[ ] Roll out Broadband, Mobile, PH&L, CC recovery
[ ] Compliance review of Mobile + PH&L + CC prompts
[ ] Deploy Analytics Dashboard
[ ] Configure AOV values per vertical for revenue metric
[ ] Set up Redis snapshot job for historical data retention
[ ] Analytics UAT sign-off
Deliverable: Full platform live across all verticals with analytics

Phase 5 — Optimisation Loop (Ongoing)
Goal: Use real performance data to continuously improve AI conversion.

[ ] Weekly review of AI vs human conversion by vertical
[ ] Update prompts for verticals below target conversion rate
[ ] Review escalation reasons — patch prompt gaps for top reasons
[ ] A/B test opening scripts on Energy (highest volume)
[ ] Review AMD false-positive rate — tune if needed
Deliverable: Continuous improvement cadence

15. Team Ownership
Team	Owns
Backend Engineering	All Node.js services, BullMQ workers, Journey API integration, Twilio + ElevenLabs integration, WebSocket server
Frontend Engineering	React Agent Dashboard, Analytics view, WebSocket client, Next.js deployment
QA / Ops	Voice sample recording, test call sign-off per vertical, AMD tuning, waterfall timing validation
Product	Prompt review per vertical, objection handling copy, cross-sell trigger rules, AOV configuration
Compliance / Legal	Mobile, PH&L, and CC prompt review and sign-off before go-live on those verticals
Data / Analytics	AOV configuration, revenue metric validation, ongoing KPI reporting
16. Risks & Mitigations
Risk	Likelihood	Impact	Mitigation
Journey API endpoints not available in required format	Medium	High	Define API contract early (Section 8.1). Backend team to work with platform team in Week 1.
Voice clone quality insufficient for phone	Low	Medium	Test and review voice-test-output.mp3 before proceeding. Re-record samples if needed.
ElevenLabs latency too high on phone call	Low	High	eleven_turbo_v2_5 + latency level 4 minimises this. Test in real call conditions before launch.
AMD false positives (human detected as voicemail)	Medium	Medium	Monitor AMD accuracy in Phase 1. Twilio AMD has ~95% accuracy — tune sensitivity if needed.
AI fails to understand thick accents or background noise	Medium	Low	Escalation triggers on 2 failed clarification attempts — always falls back to human.
Compliance gap on CC or PHL prompts	Low	High	Compliance team review required before Phase 4 go-live on those verticals.
Redis data loss on restart	Low	High	AOF persistence enabled. Use Redis Sentinel or Redis Cloud in production.
Twilio public webhook URL unavailable	Low	High	Deploy behind reliable HTTPS host (Railway, Render, AWS). Use health check monitoring.
17. Appendix — API Reference
Drop-off Webhook (Inbound)
POST /webhook/dropoff
Authorization: Bearer {internal_key}

Body:
{
  "lead_id":  "JRN-20481",
  "vertical": "energy",           // energy | broadband | mobile | phl | cc
  "stage":    "provider_details", // plan_listing | pii | provider_details | submission
  "phone":    "+447700900123",
  "plan_id":  "PLN-4421",
  "pii": {
    "full_name": "Sarah Mitchell",
    "email":     "sarah@example.com"
  }
}

Response:
{ "status": "queued", "lead_id": "JRN-20481" }
Field Save (ElevenLabs Tool Call)
POST /journey/field
Authorization: Bearer {journey_api_key}

Body:
{ "journey_id": "JRN-20481", "field_name": "postcode", "field_value": "SW1A 1AA" }

Response:
{ "success": true, "field": "postcode" }
Journey Submit (ElevenLabs Tool Call)
POST /journey/submit
Authorization: Bearer {journey_api_key}

Body:
{ "journey_id": "JRN-20481" }

Response:
{ "success": true, "reference_number": "OCT-2024-88821", "next_steps": "..." }
Escalation (ElevenLabs Tool Call)
POST /calls/escalate
Authorization: Bearer {journey_api_key}

Body:
{ "journey_id": "JRN-20481", "reason": "Confused about meter type", "sentiment": "confused" }

Response:
{ "success": true, "transferred": true }
Analytics Overview
GET /analytics/overview?from=2024-01-01&to=2024-01-31
Authorization: Bearer {internal_key}

Response:
{
  "kpis": { "contact_rate": 67, "conversion_rate": 63, ... },
  "contact_rate": [ { "day": "Mon", "voice": 62, "sms": 28, ... } ],
  "conversion_by_vertical": [ ... ],
  "escalation_reasons": [ ... ],
  "drop_stage_recovery": [ ... ],
  "revenue_recovered": [ ... ]
}
Document version 1.0 — prepared for internal engineering and product review.
All code implementations referenced in this document are available in the project repository.
