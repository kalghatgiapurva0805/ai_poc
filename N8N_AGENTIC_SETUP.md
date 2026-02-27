# n8n Agentic AI Setup — LSEG Data Operations Hub

> **Your setup**: Raspberry Pi + Docker + Cloudflare Tunnel on your own domain.
> All webhook URLs below use your domain (replace `n8n.yourdomain.com`).

---

## Automation vs Agentic AI — The Key Difference

```
AUTOMATION (what we are NOT doing):
  Webhook → SQL Query 1 → SQL Query 2 → Format → Respond
  ❌ Fixed pipeline. Every request runs the same queries in the same order.
  ❌ No reasoning. No decisions. Just plumbing.

AGENTIC AI (what we ARE doing):
  Webhook → AI Agent (LLM) ←→ Tools (SQL, Embeddings, APIs)
  ✅ LLM DECIDES which tools to call based on the input.
  ✅ LLM REASONS about the data it gets back.
  ✅ LLM CHAINS multiple tool calls if needed.
  ✅ Different inputs → different execution paths → intelligent output.
```

**Example**: User asks chatbot "Who should handle ISIN tasks in Instruments queue?"
- **Automation** would run a hardcoded SQL and return a table.
- **Agentic AI** autonomously: (1) calls "Get Team Availability" → (2) sees who handles Instruments → (3) calls "Get Resolution History" for those analysts → (4) checks leave schedule → (5) **reasons** and recommends the best person with an explanation.

---

## Architecture

```
┌───────────────────┐                    ┌──────────────────────────────────────────┐
│   UI (Browser)    │    HTTPS webhook   │  n8n on Raspberry Pi                     │
│                   │ ─────────────────► │  (Docker, Cloudflare Tunnel)             │
│  • AI Assign btn  │                    │                                          │
│  • Auto-assign    │ ◄───────────────── │  ┌─────────────────────────────────────┐ │
│  • Chatbot        │    JSON response   │  │  AI AGENT NODE (OpenAI GPT-4o)      │ │
│  • Embedding gen  │                    │  │                                     │ │
└───────────────────┘                    │  │  The LLM autonomously invokes:      │ │
                                         │  │                                     │ │
                                         │  │  ┌─── Tool: Find Similar Tasks      │ │
                                         │  │  ├─── Tool: Get Resolution History  │ │
                                         │  │  ├─── Tool: Check Leave Schedule    │ │
                                         │  │  ├─── Tool: Get Queue Workload      │ │
                                         │  │  ├─── Tool: Get Team Availability   │ │
                                         │  │  ├─── Tool: Get SLA Breaches        │ │
                                         │  │  └─── Tool: Get Task Statistics     │ │
                                         │  │                                     │ │
                                         │  │  LLM decides WHICH tools to call,   │ │
                                         │  │  in WHAT order, and HOW to combine  │ │
                                         │  │  the results into a response.       │ │
                                         │  └──────────────┬──────────────────────┘ │
                                         │                 │                        │
                                         │                 ▼                        │
                                         │  ┌─────────────────────────────────────┐ │
                                         │  │  Supabase (PostgreSQL + pgvector)   │ │
                                         │  └─────────────────────────────────────┘ │
                                         └──────────────────────────────────────────┘
```

---

## Step 1: n8n on Raspberry Pi with Docker

### 1a. Install Docker (if not already)

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in, then verify:
docker --version
```

### 1b. Run n8n with Docker Compose

Create `~/n8n/docker-compose.yml`:

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=n8n.yourdomain.com
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://n8n.yourdomain.com/
      - N8N_SECURE_COOKIE=true
      - GENERIC_TIMEZONE=Asia/Kolkata
      - N8N_DEFAULT_BINARY_DATA_MODE=filesystem
      # AI Agent settings
      - N8N_AI_ENABLED=true
    volumes:
      - ./n8n_data:/home/node/.n8n
      - ./n8n_files:/files
```

> **IMPORTANT**: Set `WEBHOOK_URL` to your Cloudflare tunnel domain.
> This ensures n8n generates correct webhook URLs like `https://n8n.yourdomain.com/webhook/ai-assign`.

```bash
cd ~/n8n
docker compose up -d
```

### 1c. Cloudflare Tunnel (you already have this)

Your Cloudflare tunnel should route:
```
n8n.yourdomain.com → localhost:5678
```

Verify: Open `https://n8n.yourdomain.com` in your browser → you should see the n8n login page.

### 1d. Verify Webhook Accessibility

After creating any workflow with a webhook, test from your local machine:
```bash
curl -X POST https://n8n.yourdomain.com/webhook-test/ai-assign \
  -H "Content-Type: application/json" \
  -d '{"test": true}'
```

You should get a response (even if it's an error from the workflow — that means the tunnel works).

---

## Step 2: Add Credentials in n8n

Go to `https://n8n.yourdomain.com` → **Settings → Credentials**:

### 2a. OpenAI Credential
- Name: `OpenAI`
- API Key: from https://platform.openai.com/api-keys

### 2b. Postgres Credential (Supabase)
- Name: `Supabase DB`
- Type: **Postgres**
- Host: `db.hsnzhluqydtlxsrymvdr.supabase.co`
- Port: `5432`
- Database: `postgres`
- User: `postgres`
- Password: Your Supabase database password (Project Settings → Database → Connection string)
- SSL: **Enable** (required for Supabase)

Test both credentials to make sure they connect.

---

## Step 3: Workflow 1 — AI Task Assignment Agent (Agentic)

### What Makes This Agentic (Not Automation)

```
AUTOMATION approach (old, bad):
  Webhook → Query analysts → Query leaves → Query history → Hardcoded prompt → Respond
  ❌ Always runs the same 3 queries regardless of task complexity.

AGENTIC approach (what we build):
  Webhook → AI Agent receives task + pre-filtered candidates
           → LLM DECIDES: "Do I need similar task history? Let me check."
           → LLM calls Tool: Find Similar Tasks
           → LLM REASONS: "Analyst X resolved 3 similar tasks in 25 min avg"
           → LLM DECIDES: "Is this analyst on leave soon? Let me check."
           → LLM calls Tool: Check Leave Schedule
           → LLM produces final ranking with rich reasoning
  ✅ Different tasks trigger different tool calls.
  ✅ Simple tasks → LLM re-ranks directly (fast, 1 step).
  ✅ Complex tasks → LLM chains multiple tools (thorough, multi-step).
```

### Create the Workflow

**New Workflow** → Name: `AI Task Assignment Agent`

---

#### Node 1: Webhook
- **Type**: Webhook
- **HTTP Method**: POST
- **Path**: `ai-assign`
- **Response Mode**: Last Node
- **Authentication**: None (add Header Auth for production)

Produces URL: `https://n8n.yourdomain.com/webhook/ai-assign`

**Incoming payload** (from lseg-app.js):
```json
{
  "task_id": "task-xxx",
  "mode": "suggest",
  "task_context": {
    "ref": "TSK-100", "queue": "Instruments", "queue_id": "instruments",
    "priority": "High", "field": "ISIN", "rule": "Not Null",
    "domain_id": "equities", "domain": "Equities",
    "sla_deadline": "2025-02-28T10:00:00Z", "outcomes_count": 15
  },
  "eligible_analysts": [
    {
      "analyst_id": "john@lseg.com", "name": "John Smith",
      "active_tasks": 2, "experience_yrs": 5,
      "speciality": ["ISIN", "CFI Code"],
      "queues": ["Instruments", "Quotes"],
      "avg_resolution_mins": 35,
      "working_hrs": "09:00-17:00", "timezone": "Asia/Kolkata",
      "on_leave_today": false, "leave_note": null
    },
    {
      "analyst_id": "jane@lseg.com", "name": "Jane Doe",
      "active_tasks": 4, "experience_yrs": 3,
      "speciality": ["Effective To/From"],
      "queues": ["Instruments"],
      "avg_resolution_mins": 52,
      "working_hrs": "09:00-17:00", "timezone": "Europe/London",
      "on_leave_today": true, "leave_note": "Annual Leave"
    }
  ]
}
```

> **Note**: The frontend only does prerequisite filtering (same queue + same domain).
> All scoring, ranking, and reasoning is done by YOU — the AI Agent.

---

#### Node 2: AI Agent (OpenAI GPT-4o) — THE BRAIN

- **Type**: AI Agent (under "Advanced AI" in node palette)
- **Chat Model**: OpenAI Chat Model → `gpt-4o`
- **Agent Type**: Tools Agent
- **System Message**:

```
You are an Agentic AI Task Assignment Agent for LSEG Data Operations.

You receive a task to assign and a list of ELIGIBLE analysts (already filtered by matching queue and domain).
Your job: Score, rank, and explain the best analyst for this task using your reasoning and available tools.

## YOUR AGENTIC CAPABILITIES
You have database tools available. USE THEM to make intelligent decisions:
- Use "Find Similar Resolved Tasks" to check if any analyst resolved similar tasks before.
- Use "Get Analyst Detail" to get deeper info about a specific analyst.
- Use "Check Leave Schedule" to see when an on-leave analyst will return.

You DECIDE which tools to call. Not every task needs every tool:
- Simple task with clear best candidate? → Score directly and explain.
- Complex task or close candidates? → Call tools to break the tie.
- Urgent SLA? → Check who resolved similar tasks fastest.

## TASK TO ASSIGN
{{ $json.body.task_context }}

## ELIGIBLE ANALYSTS (same queue + domain, raw data — YOU score them)
{{ $json.body.eligible_analysts }}

## SCORING DIMENSIONS (5 dimensions, score each 0-100)
1. **Availability** (25%): Is the analyst available today? On-leave analysts CAN still be assigned (they start when back) but score them lower.
2. **Workload** (25%): Fewer active_tasks = higher score. Compare analysts relative to each other.
3. **Speciality** (20%): Does the analyst's speciality array match the task field? (e.g., ISIN, CFI Code, Effective To/From). Use the "Find Similar Resolved Tasks" tool to check past experience.
4. **Experience** (15%): More years of experience = higher score.
5. **SLA Fit** (15%): If sla_deadline is close, prefer analysts with faster avg_resolution_mins.

## IMPORTANT RULES
- On-leave analysts CAN be assigned — they just start when back. Note this in reasoning.
- If two analysts are close in score, use tools to break the tie.
- Provide clear, specific reasoning citing actual data (not generic statements).

## OUTPUT FORMAT
Return ONLY a valid JSON array — no markdown fences, no extra text:
[{
  "analyst_id": "email@example.com",
  "overall_score": 85,
  "scores": {
    "Availability": 100,
    "Workload": 80,
    "Speciality": 90,
    "Experience": 70,
    "SLA Fit": 85
  },
  "reasoning": "John resolved 3 similar ISIN null-check tasks in avg 35 min. Available today with only 2 active tasks. Best ISIN specialist for this task.",
  "strengths": ["ISIN Specialist", "Low Workload", "Fast Resolver"],
  "risks": ["None identified"],
  "est_resolution_min": 35
}]

Return top 3 candidates ranked by overall_score.
```

- **Output Parser**: Auto (or None if not available)
- **Memory**: None needed (single-turn)

---

#### Tool 1: "Find Similar Resolved Tasks" (Postgres)

Attach this as a **Tool** sub-node to the AI Agent.

- **Tool Name**: `find_similar_resolved_tasks`
- **Tool Description**: `Find resolved tasks similar to the current one by field and rule. Returns which analysts resolved them and how fast. Use this to identify specialists.`
- **Operation**: Execute Query
- **Query**:

```sql
SELECT t.ref, t.field, t.rule, t.assignee_id, a.full_name as resolver_name,
  EXTRACT(EPOCH FROM (t.resolved_at - t.activated_at))/60 as resolution_mins,
  t.outcomes_count
FROM tasks t
LEFT JOIN analysts a ON a.id = t.assignee_id
WHERE t.status = 'Resolved'
  AND t.field = '{{ $fromAI("field", "The validation field to match, e.g. ISIN") }}'
  AND t.queue_id = '{{ $fromAI("queue_id", "The queue ID to match") }}'
ORDER BY t.resolved_at DESC
LIMIT 10
```

> **Why this is agentic**: The LLM decides whether to call this tool. For a simple workload-based assignment, it won't bother. For a complex ISIN+LEI task, it will check who has resolved similar ones.

---

#### Tool 2: "Get Analyst Detail" (Postgres)

- **Tool Name**: `get_analyst_detail`
- **Tool Description**: `Get detailed information about a specific analyst including their skills, queues, workload, and performance history. Use when you need deeper info to break a tie between candidates.`
- **Query**:

```sql
SELECT a.id, a.full_name, a.active_tasks, a.experience_yrs,
  a.avg_resolution_mins, a.working_hrs, a.timezone,
  array_to_string(a.queue_ids, ', ') as queues,
  array_to_string(a.domain_ids, ', ') as domains,
  array_to_string(a.speciality, ', ') as skills,
  (SELECT COUNT(*) FROM tasks t2
   WHERE t2.assignee_id = a.id AND t2.status NOT IN ('Resolved','Closed')) as actual_active,
  (SELECT COUNT(*) FROM resolution_history rh WHERE rh.analyst_id = a.id) as total_resolved,
  (SELECT ROUND(AVG(rh.resolution_mins)) FROM resolution_history rh WHERE rh.analyst_id = a.id) as overall_avg_mins
FROM analysts a
WHERE a.id = '{{ $fromAI("analyst_id", "The analyst email/ID to look up") }}'
```

---

#### Tool 3: "Check Leave Schedule" (Postgres)

- **Tool Name**: `check_leave_schedule`
- **Tool Description**: `Check if an analyst is currently on leave or has upcoming leave. Use this to determine if an analyst can start working on the task immediately or will start later.`
- **Query**:

```sql
SELECT al.analyst_id, a.full_name, al.type, al.date_from, al.date_to,
  CASE
    WHEN al.date_from <= CURRENT_DATE AND al.date_to >= CURRENT_DATE THEN 'Currently on leave'
    WHEN al.date_from > CURRENT_DATE THEN 'Upcoming leave'
  END as leave_status,
  al.date_to - CURRENT_DATE as days_until_return
FROM analyst_leaves al
JOIN analysts a ON a.id = al.analyst_id
WHERE al.analyst_id = '{{ $fromAI("analyst_id", "The analyst ID to check leave for") }}'
  AND al.date_to >= CURRENT_DATE
ORDER BY al.date_from ASC
```

---

#### Node 3: Respond to Webhook
- **Type**: Respond to Webhook
- **Response Body**: `{{ $json.output }}`
- **Response Headers**: `Content-Type: application/json`

---

#### Wiring

```
Webhook ──► AI Agent (GPT-4o) ──► Respond to Webhook
               │
               ├── Tool: Find Similar Resolved Tasks
               ├── Tool: Get Analyst Detail
               └── Tool: Check Leave Schedule
```

The AI Agent is the **central brain**. It receives the webhook payload, reasons about it, and **autonomously decides** whether to call any tools before producing its final ranking.

---

## Step 4: Workflow 2 — Chatbot Agent (Agentic with Tools)

### What Makes This Agentic

The chatbot has **7 SQL tools** attached. When a user asks a question, the LLM **autonomously**:
1. Parses the natural language question
2. Decides which tool(s) to call
3. Processes the results
4. Chains additional tool calls if needed
5. Formats a natural language response

**Example execution traces**:
```
User: "SLA breaches today"
Agent: calls Get SLA Breaches → formats response

User: "Who should handle the Instruments queue?"
Agent: calls Get Team Availability → calls Get Queue Workload → calls Get Resolution History
       → reasons about the best fit → responds

User: "Operations summary for today"
Agent: calls Get Task Statistics → calls Get SLA Breaches → calls Get Team Availability
       → combines all data → generates executive summary
```

### Create the Workflow

**New Workflow** → Name: `Chatbot Agent`

---

#### Node 1: Webhook
- **Type**: Webhook
- **HTTP Method**: POST
- **Path**: `chat`
- **Response Mode**: Last Node

Produces URL: `https://n8n.yourdomain.com/webhook/chat`

---

#### Node 2: AI Agent (OpenAI GPT-4o-mini)

- **Type**: AI Agent
- **Chat Model**: OpenAI Chat Model → `gpt-4o-mini` (cheaper, fast enough for chat)
- **Agent Type**: Tools Agent
- **System Message**:

```
You are the LSEG Data Operations AI Assistant. You help operations managers monitor tasks, SLA compliance, team availability, and workload distribution.

You have access to live database tools. ALWAYS use them to answer questions. NEVER guess or make up numbers.

## AGENTIC BEHAVIOR
- Decide which tools to call based on the user's question
- Chain multiple tool calls if you need data from different sources
- Cross-reference data: e.g., if someone is on leave AND has high workload, mention both
- Provide actionable recommendations, not just data dumps

## RESPONSE FORMATTING
- Use clear structure with headers and bullet points
- Highlight urgent items (SLA breaches, unassigned critical tasks)
- Include specific counts and analyst names
- Provide recommendations when relevant
- Keep responses concise but thorough

Today's date: {{ new Date().toISOString().split('T')[0] }}

The user's message: {{ $json.body.message }}
```

---

#### Tool 1: "Get Active Tasks" (Postgres)

- **Tool Name**: `get_active_tasks`
- **Description**: `Get all active tasks that are not resolved or closed, with their SLA deadlines, assignees, priorities, and queue information. Use this for task overviews and workload analysis.`

```sql
SELECT t.id, t.ref, t.status, t.priority, t.field, t.rule,
  t.sla_deadline, t.assignee_id, t.outcomes_count, t.open_count,
  t.created_at, q.name as queue_name, a.full_name as assignee_name,
  ROUND(EXTRACT(EPOCH FROM (t.sla_deadline - NOW()))/3600, 1) as hours_to_sla
FROM tasks t
LEFT JOIN queues q ON q.id = t.queue_id
LEFT JOIN analysts a ON a.id = t.assignee_id
WHERE t.status NOT IN ('Resolved', 'Closed')
ORDER BY t.sla_deadline ASC
```

---

#### Tool 2: "Get SLA Breaches" (Postgres)

- **Tool Name**: `get_sla_breaches`
- **Description**: `Get tasks that have already breached SLA or will breach within the next 4 hours. Includes urgency level (BREACHED, CRITICAL, AT_RISK). Use for SLA monitoring questions.`

```sql
SELECT t.ref, t.field, t.priority, t.status, t.sla_deadline,
  t.assignee_id, a.full_name as assignee_name, q.name as queue_name,
  ROUND(EXTRACT(EPOCH FROM (t.sla_deadline - NOW()))/3600, 1) as hours_remaining,
  CASE
    WHEN t.sla_deadline < NOW() THEN 'BREACHED'
    WHEN t.sla_deadline < NOW() + INTERVAL '1 hour' THEN 'CRITICAL'
    WHEN t.sla_deadline < NOW() + INTERVAL '2 hours' THEN 'AT_RISK'
    ELSE 'WARNING'
  END as urgency
FROM tasks t
LEFT JOIN analysts a ON a.id = t.assignee_id
LEFT JOIN queues q ON q.id = t.queue_id
WHERE t.status NOT IN ('Resolved', 'Closed')
  AND t.sla_deadline < NOW() + INTERVAL '4 hours'
ORDER BY t.sla_deadline ASC
```

---

#### Tool 3: "Get Team Availability" (Postgres)

- **Tool Name**: `get_team_availability`
- **Description**: `Get all analysts with their availability status (Available or On Leave), current active tasks, experience, skills, queues they handle, and workload. Use for team overview and availability questions.`

```sql
SELECT a.id, a.full_name, a.active_tasks, a.experience_yrs,
  a.avg_resolution_mins, a.working_hrs, a.timezone,
  array_to_string(a.queue_ids, ', ') as queues,
  array_to_string(a.domain_ids, ', ') as domains,
  array_to_string(a.speciality, ', ') as skills,
  CASE WHEN EXISTS (
    SELECT 1 FROM analyst_leaves al
    WHERE al.analyst_id = a.id
      AND al.date_from <= CURRENT_DATE AND al.date_to >= CURRENT_DATE
  ) THEN 'On Leave' ELSE 'Available' END as today_status
FROM analysts a
ORDER BY a.active_tasks DESC
```

---

#### Tool 4: "Get Leave Schedule" (Postgres)

- **Tool Name**: `get_leave_schedule`
- **Description**: `Get all current and upcoming analyst leaves. Use for leave-related questions and planning.`

```sql
SELECT al.analyst_id, a.full_name, al.type, al.date_from, al.date_to,
  CASE
    WHEN al.date_from <= CURRENT_DATE AND al.date_to >= CURRENT_DATE THEN 'Currently on leave'
    ELSE 'Upcoming'
  END as leave_status,
  (al.date_to - al.date_from + 1) as duration_days
FROM analyst_leaves al
JOIN analysts a ON a.id = al.analyst_id
WHERE al.date_to >= CURRENT_DATE
ORDER BY al.date_from ASC
```

---

#### Tool 5: "Get Task Statistics" (Postgres)

- **Tool Name**: `get_task_statistics`
- **Description**: `Get task counts broken down by status and priority, including unassigned counts and SLA breach counts. Use for summary, overview, and statistics questions.`

```sql
SELECT
  status, priority,
  COUNT(*) as total,
  COUNT(*) FILTER (WHERE assignee_id IS NULL) as unassigned,
  COUNT(*) FILTER (WHERE sla_deadline < NOW() AND status NOT IN ('Resolved','Closed')) as sla_breached
FROM tasks
GROUP BY status, priority
ORDER BY
  CASE status WHEN 'New' THEN 1 WHEN 'Active' THEN 2 WHEN 'Pending' THEN 3 WHEN 'Resolved' THEN 4 ELSE 5 END,
  CASE priority WHEN 'Critical' THEN 1 WHEN 'High' THEN 2 WHEN 'Medium' THEN 3 ELSE 4 END
```

---

#### Tool 6: "Get Queue Workload" (Postgres)

- **Tool Name**: `get_queue_workload`
- **Description**: `Get workload breakdown per queue — active tasks, unassigned tasks, SLA breaches, and analyst count. Use for queue-specific questions and workload distribution.`

```sql
SELECT q.name as queue_name, q.id as queue_id,
  COUNT(t.id) FILTER (WHERE t.status NOT IN ('Resolved','Closed')) as active_tasks,
  COUNT(t.id) FILTER (WHERE t.assignee_id IS NULL AND t.status NOT IN ('Resolved','Closed')) as unassigned,
  COUNT(t.id) FILTER (WHERE t.sla_deadline < NOW() AND t.status NOT IN ('Resolved','Closed')) as sla_breached,
  (SELECT COUNT(*) FROM analysts a WHERE q.id = ANY(a.queue_ids)) as analyst_count
FROM queues q
LEFT JOIN tasks t ON t.queue_id = q.id
GROUP BY q.id, q.name
ORDER BY active_tasks DESC
```

---

#### Tool 7: "Get Resolution History" (Postgres)

- **Tool Name**: `get_resolution_history`
- **Description**: `Get analyst performance history — average resolution time, tasks resolved, outcomes fixed. Use for performance comparison and analyst recommendation questions.`

```sql
SELECT rh.analyst_id, a.full_name,
  COUNT(*) as tasks_resolved,
  ROUND(AVG(rh.resolution_mins)) as avg_resolution_mins,
  ROUND(AVG(rh.outcomes_fixed)) as avg_outcomes_fixed,
  MIN(rh.resolution_mins) as fastest_resolution,
  MAX(rh.resolution_mins) as slowest_resolution
FROM resolution_history rh
JOIN analysts a ON a.id = rh.analyst_id
GROUP BY rh.analyst_id, a.full_name
ORDER BY avg_resolution_mins ASC
```

---

#### Node 3: Respond to Webhook
- **Response Body**: `{{ JSON.stringify({ reply: $json.output }) }}`
- **Response Content Type**: `application/json`

---

#### Wiring

```
Webhook ──► AI Agent (GPT-4o-mini) ──► Respond to Webhook
               │
               ├── Tool: Get Active Tasks
               ├── Tool: Get SLA Breaches
               ├── Tool: Get Team Availability
               ├── Tool: Get Leave Schedule
               ├── Tool: Get Task Statistics
               ├── Tool: Get Queue Workload
               └── Tool: Get Resolution History
```

---

## Step 5: Workflow 3 — Embedding Generator (Automation Helper)

> This is the one workflow that IS automation (not agentic) — and that's fine.
> Embedding generation is a deterministic task: take text → call API → store vector.

### Create the Workflow

**New Workflow** → Name: `Embedding Generator`

#### Node 1: Webhook
- **HTTP Method**: POST
- **Path**: `embed-task`
- **Response Mode**: Last Node

Produces URL: `https://n8n.yourdomain.com/webhook/embed-task`

#### Node 2: Postgres — Fetch Task Text

```sql
SELECT id, description, field, rule,
  COALESCE(description, '') || ' Field: ' || COALESCE(field, '') || ' Rule: ' || COALESCE(rule, '') as embed_text
FROM tasks
WHERE id = '{{ $json.body.task_id }}'
```

#### Node 3: HTTP Request — OpenAI Embeddings API

- **Method**: POST
- **URL**: `https://api.openai.com/v1/embeddings`
- **Authentication**: Header Auth → `Authorization: Bearer {{$credentials.OpenAI.apiKey}}`
- **Body (JSON)**:

```json
{
  "model": "text-embedding-3-small",
  "input": "{{ $json.embed_text }}"
}
```

> Or use the **OpenAI node** in n8n directly if available (Type: Embedding).

#### Node 4: Postgres — Store Embedding

```sql
UPDATE tasks
SET task_embedding = '{{ JSON.stringify($json.data[0].embedding) }}'::vector
WHERE id = '{{ $node["Fetch Task Text"].json.id }}'
```

#### Node 5: Respond to Webhook

```json
{ "status": "ok", "task_id": "{{ $node['Fetch Task Text'].json.id }}" }
```

#### Wiring

```
Webhook → Fetch Task Text → OpenAI Embeddings → Store Embedding → Respond
```

---

## Step 6: Configure Your Frontend

Update `lseg-app.js` with your Cloudflare tunnel URLs:

```javascript
const N8N_ASSIGN_URL = 'https://n8n.yourdomain.com/webhook/ai-assign';
const N8N_CHAT_URL   = 'https://n8n.yourdomain.com/webhook/chat';
const N8N_BATCH_URL  = '';  // Optional: for future bulk assignment
const N8N_EMBED_URL  = 'https://n8n.yourdomain.com/webhook/embed-task';
```

Then in the UI → **AI Settings** → toggle **n8n AI Agent** ON.

### What Happens With Each Toggle State

| Toggle | AI Assign Click | Auto-Assign on Create | Chatbot |
|--------|----------------|----------------------|---------|
| **n8n ON** | SQL pre-filter → n8n Agent re-ranks with tools | SQL pre-filter → n8n Agent picks best | n8n Agent with 7 SQL tools |
| **n8n OFF** | SQL scoring only (local) | SQL scoring only (local) | Local chatbot (keyword matching) |
| **n8n ON + fail** | Error shown + manual assign | Error notification | Falls back to local |

---

## Step 7: Activate & Test

### 7a. Activate Workflows

In n8n, for each workflow:
1. Click the toggle in the top-right to **Activate** it
2. This changes URLs from `/webhook-test/...` to `/webhook/...`

> **Important**: While developing, use the **test** URLs (they only work when the workflow editor is open).
> For production, **activate** the workflow to get permanent webhook URLs.

### 7b. Test AI Task Assignment

1. Open your UI → find an unassigned task → click **⚡ AI Assign**
2. Watch the n8n execution log (`https://n8n.yourdomain.com/executions`)
3. You should see:
   - Webhook receives the payload
   - AI Agent processes it (may call tools)
   - Response with ranked suggestions
4. In the UI: modal shows ranked analysts with scores, reasoning, strengths, risks

**What to check in n8n execution**:
- Did the Agent call any tools? (Check the execution trace)
- If the task was simple → Agent should re-rank directly (0 tool calls = efficient)
- If the task was complex → Agent should have called "Find Similar Tasks" (1-2 tool calls = thorough)

### 7c. Test Chatbot

1. Open the chat panel → type: **"SLA breaches today"**
2. In n8n execution: Agent should call `Get SLA Breaches` tool
3. Response should list actual breached tasks with details

Try more questions:
- "Who is available in Instruments queue?"
- "Operations summary"
- "Which analyst has the highest workload?"
- "Show me unassigned critical tasks"
- "Who resolved the most tasks this month?"

### 7d. Test Embedding Generator

1. Create a new task in the UI
2. Check n8n execution: `embed-task` workflow should fire
3. Verify in Supabase: `SELECT id, task_embedding IS NOT NULL FROM tasks ORDER BY created_at DESC LIMIT 1`

### 7e. Test Auto-Assign on Task Creation

1. In AI Settings → turn on **Auto-assign on create**
2. Create a new task
3. It should automatically:
   - SQL pre-filter candidates
   - Call n8n AI Agent
   - Assign the top-ranked analyst
   - Show notification: "TSK-xxx assigned to John Smith via AI AUTO"

---

## Step 8: n8n Tips for Raspberry Pi

### Performance
- Raspberry Pi 4 (4GB) handles n8n + AI Agent workflows fine
- Each workflow execution: ~100ms local + 2-3s waiting for OpenAI
- The bottleneck is always OpenAI API latency, not your Pi

### Memory
```bash
# Check n8n memory usage
docker stats n8n
```
Typical: 200-400MB. If tight, set in docker-compose.yml:
```yaml
    deploy:
      resources:
        limits:
          memory: 512M
```

### Auto-restart
Docker `restart: unless-stopped` handles Pi reboots automatically.

### Logs
```bash
docker logs n8n --tail 100 -f
```

### Updates
```bash
cd ~/n8n
docker compose pull
docker compose up -d
```

---

## How the Agentic Flow Works End-to-End

### Single Task Assignment (AI Assign click)

```
1. User clicks "⚡ AI Assign" on a task
2. Frontend (lseg-app.js):
   a. Runs localScoring() → scores ALL eligible analysts by SQL rules
   b. Picks top 5 candidates with scores, reasoning, strengths, risks
   c. Sends to n8n: { task_context, pre_filtered_candidates, not_recommended }
3. n8n AI Agent (GPT-4o):
   a. Reads the pre-filtered candidates and task context
   b. DECIDES: "This is an ISIN task, let me check similar resolved tasks"
   c. Calls Tool: Find Similar Resolved Tasks (field=ISIN, queue=instruments)
   d. Gets back: "Analyst X resolved 5 similar tasks in avg 28 min"
   e. REASONS: Adjusts scores based on this new information
   f. Returns top 3 with intelligent reasoning
4. Frontend renders modal:
   - Top 3 ranked (cards with scores, bars, reasoning, assign buttons)
   - Not Recommended section (lower-ranked analysts with reasons)
   - Manual assign dropdown
```

### Auto-Assign on Task Creation

```
1. User creates task with auto-assign ON
2. Frontend:
   a. Creates task in Supabase
   b. Fires embedding generation (async, fire-and-forget)
   c. Runs localScoring() → top 5 candidates
   d. Calls n8n AI Agent with candidates
   e. Gets top-ranked analyst
   f. Assigns automatically
   g. Shows notification: "TSK-xxx assigned to John Smith via AI AUTO"
```

### Chatbot Query

```
1. User types: "Who should handle ISIN tasks in Instruments queue?"
2. Frontend sends to n8n: { message: "Who should handle ISIN..." }
3. n8n AI Agent (GPT-4o-mini):
   a. DECIDES: "I need team availability and resolution history"
   b. Calls Tool: Get Team Availability → gets all analysts
   c. Calls Tool: Get Resolution History → gets performance data
   d. REASONS: Filters to Instruments queue analysts, ranks by ISIN experience
   e. Returns natural language recommendation
4. Frontend displays the response in chat panel
```

---

## Appendix A: Troubleshooting

| Issue | Solution |
|-------|----------|
| Webhook returns 404 | Workflow not activated. Toggle it ON in n8n. |
| Webhook returns 502 | Cloudflare tunnel not running. Check `cloudflared` service. |
| AI Agent returns empty | Check OpenAI credential. Check execution log for errors. |
| "CORS error" in browser | Add to n8n env: `N8N_EDITOR_BASE_URL=https://n8n.yourdomain.com` |
| Agent doesn't call tools | Normal — simple tasks don't need tools. Check execution trace. |
| Slow response (>10s) | OpenAI latency. Switch to `gpt-4o-mini` for faster responses. |
| Pi running out of memory | Limit Docker memory: `deploy.resources.limits.memory: 512M` |
| Postgres SSL error | Ensure SSL is enabled in the n8n Postgres credential. |

## Appendix B: Security for Production

### Add Webhook Authentication

In each Webhook node → **Authentication** → **Header Auth**:
- Header Name: `X-API-Key`
- Header Value: (generate a random key, e.g., `openssl rand -hex 32`)

Then in `lseg-app.js`, add the header to all fetch calls:
```javascript
headers: {
  'Content-Type': 'application/json',
  'X-API-Key': 'your-generated-key'
}
```

### Cloudflare Access (Optional)

For extra security, add a Cloudflare Access policy on `n8n.yourdomain.com`:
- Allow: your email / IP range
- Block: everyone else
- Exception: webhook paths (use a Service Auth rule)

---

## Appendix C: Future — Batch Bulk Assignment (Concept)

> Not implemented yet. Just the concept for when you need it.

For bulk assignment of 50+ tasks:
1. Frontend SQL pre-filters top 3 candidates per task
2. Batches tasks into groups of 10
3. Each batch = 1 LLM call (GPT-4o-mini) with cross-task load balancing
4. 50 tasks = 5 LLM calls, not 50

This requires a separate n8n workflow (`/webhook/batch-assign`) with a batch-aware AI Agent prompt that handles multiple tasks in one call.

**When to build this**: When you regularly have 20+ unassigned tasks to assign at once.
