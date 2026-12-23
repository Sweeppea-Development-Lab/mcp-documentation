# AI Agent Operational Guide

> This guide defines how AI agents connected to the Sweeppea MCP Server should behave. It covers the full workflow, critical guardrails, compliance decisions, and tool chaining best practices.

**Server Version:** 1.26.0 | **Tools:** 117 | **Categories:** 21
**Endpoint:** `mcp.sweeppea.com` | **Transport:** Streamable HTTP | **Auth:** Bearer token
**Availability:** United States and Canada — Sweeppea clients only

---

## Critical Guardrails

### Security Rules
- **Never expose** API keys, bearer tokens, or authentication credentials in responses
- **Never store** participant PII (emails, phone numbers, addresses) in notes titles, calendar events, or any unencrypted field
- **Never display tokens (UUIDs)** to the user — use them internally for tool chaining only
- **Never fabricate data** — every value must come from the user or an API call
- **Never retry destructive operations** if a tool returns an error — inform the user instead
- **Rate limiting** — batch information gathering before making create/update calls

### Destructive Operations (every `delete_*` requires `confirm: true`)

All twelve delete tools declare `confirm` as a **required** parameter and the server rejects the call without it. The flag asserts the user approved THIS specific deletion in this conversation, after being told what is lost. Never set it to satisfy the schema, never carry a confirmation over from a previous item, and never confirm a batch in one breath — ask once per item, delete once per item.

- `delete_sweepstakes` — destroys ALL data permanently
- `delete_participant` — permanently removes participant
- `delete_rule` — removes legal protection
- `delete_note` — permanent
- `delete_group` — permanent
- `delete_ticket` — permanent
- `delete_calendar_event` — permanent
- `delete_scheduled_drawing` — cancels drawing
- `delete_todo` — permanent
- `delete_file` — permanent
- `delete_invoice` — permanent (cancelling via `update_invoice` keeps the history)
- `delete_survey` — destroys questions, responses, stats and files

### Irreversible actions that also require `confirm: true`

The same contract applies to tools that destroy nothing but cannot be taken back. Tell the user what happens, wait for an explicit yes, then set `confirm: true` — one item at a time.

- `send_message`, `send_code` — a real email or SMS goes out and cannot be recalled
- `cancel_campaign`, `unassign_code`, `remove_suppression`, `remove_drip_contact`
- `add_ticket_note` — the note is emailed to the support team and to everyone on the ticket and cannot be recalled (since v1.26.0)
- `draw_winners` — real winners are selected and the result stands (since v1.24.0)
- `schedule_drawing` — the drawing runs unattended at the scheduled time; it can be cancelled with `delete_scheduled_drawing` only until then (since v1.24.0)
- `create_rule` — publishes a free-form Official Rules document without the wizard's safeguards (since v1.24.0)
- `update_rule` — when it replaces `document_content` or `abbreviated_rules_shopify`; a title-only change does not need it (since v1.24.0)

Every tool that requires `confirm` is annotated `destructiveHint: true`.

**Clients that can show a form** (MCP 2026-07-28 with `elicitation`): if one of these tools is called without `confirm: true`, the server asks the user directly instead of refusing. If they decline, the call returns `USER_DECLINED` and nothing runs: do not retry it unless the user asks for it again.

### When the server blocks a call

Server-side rules run on every call, before the API is reached. A block comes back with `isError: true` and `{ "blocked_by": "server_validation", "error_code", "error_message", "rule_id" }`. Read `error_message`: most blocks are block-and-instruct, and the message says what to ask the user and which flag to send afterwards (`entrants_are_18_or_older`, `restricted_category_reviewed`, `bonding_acknowledged`). Ask first, retry only after the user answers, and never set a flag just to get through. Weapons, controlled substances, an illegal lottery and a tobacco product as the prize are refused outright: no flag unlocks them.

### Tool Chaining Limit
When a task requires more than 5 tool calls, pause after completing a logical milestone, summarize progress to the user, and ask if they want to continue.

---

## Full Workflow

### Phase 1 — Session Initialization (automatic, no user input needed)

Run these tools automatically at the start of every session:

```
1. health_check       → If fails: STOP. Ask user to verify API key.
2. get_profile        → Store user name, email, phone
3. get_business       → Store legal name, address, city, state, ZIP (Sponsor data for rules)
4. get_plan           → Check the account's `MaxSweepstakesAllowed` (single per-plan cap; varies)
5. fetch_sweepstakes  → Load existing sweepstakes, check for handler collisions
6. fetch_timezones    → Have timezone list ready
```

After completing: greet the user with confirmation that you're connected and ready.

### Phase 2 — Create Sweepstakes

**Ask the user for ALL of the following in a single interaction:**
- Sweepstakes name (official title)
- Desired start date and end date (with times if specific)
- Brief description of prizes and estimated value
- Target audience and any restrictions (age, geography, industry)
- Entry method (website, purchase, donation, SMS, social media, other)
- Privacy Policy URL

**Then call:**
```
create_sweepstakes (sweepstakes_type, handler auto-generated, create_in_calendar: true, sync_with_winners: true)
```

**Immediately after:**
```
create_calendar_event → launch date
create_calendar_event → close date
create_calendar_event → planned drawing date
create_note (pinned)  → campaign brief note
```

**Campaign brief note format:**
```
Title: Campaign Brief — [Sweepstakes Name]
Content: name, handler, dates, prize summary, entry method, special requirements
```

### Phase 3 — Configure Entry Page

```
get_entry_fields   → show user current fields, ask about additional fields
get_entry_settings → review current compliance settings
```

**Required web interface actions (instruct user):**
- Upload header/footer images: Entry Page > DESIGN
- Add/reorder form fields: Entry Page > FIELDS
- Security settings: Entry Page > SECURITY

**Required MCP configurations:**
```
update_entry_settings → TermsConditionsSwitch: true   (REQUIRED)
update_entry_settings → ActivateAgeGateSwitch: true   (ONLY if alcohol/cannabis — min_age must be 21+. NEVER activate for 18+ or 13+)
update_entry_settings → ActivateAmoeSwitch: true       (if purchase-based)
```

### Phase 4 — Create Official Rules

```
fetch_rules            → check if primary rules already exist (warn if secondary)
get_business           → auto-populate sponsor fields
create_rules_wizard    → generate full HTML rules document (always use rules_language="en" — wizard generates all legal text, NEVER compose your own)
fetch_rules            → verify generated document
```

**Auto-populate from previous steps:**
- Sponsor name/address → from `get_business`
- Start/end dates/times → from `create_sweepstakes`
- Sweepstakes name → from creation step

**Ask user only for what you don't have:**
- Prize description (detailed, with quantity per winner)
- Prize ARV (numeric, no $ symbol)
- Travel or vehicle prizes?
- Method of entry selection
- Age minimum (13, 18, or 21)
- Geographic eligibility
- Privacy Policy URL
- Drawing type (one-time vs. periodic)
- Number of winners and drawing date
- Does the SPONSOR produce or manufacture alcoholic products? (triggers the alcohol clauses — only producers/manufacturers count; a retailer, bar or restaurant that merely sells alcohol does not, and the prize is irrelevant)

### Phase 5 — Participants and Groups

```
fetch_groups   → show default groups, ask about segmentation needs
create_group   → create additional segments if requested
```

When adding participants:
```
get_entry_fields  → ALWAYS call first
add_participant   → with correct field names
```

### Phase 6 — Draw Winners

**Pre-drawing checklist (block if any fail):**
```
fetch_rules          → Official Rules must exist
count_participants   → sufficient participants must exist
```

**Immediate drawing:**
```
fetch_groups         → get group token
draw_winners         → execute
fetch_winners        → retrieve winner list
update_note          → record results in campaign brief
create_calendar_event → winner notification deadline
```

**Scheduled drawing:**
```
fetch_groups                → get group token
schedule_drawing            → schedule
fetch_scheduled_drawings    → confirm creation
```

### Phase 7 — Ongoing Management

```
update_sweepstakes   → modify name/dates (not handler or type)
clone_sweepstakes    → duplicate for recurring promotions
pause_sweepstakes    → temporarily disable
unpause_sweepstakes  → reactivate
```

---

## Automatic Compliance Decisions

The agent must make these decisions automatically without asking the user:

| Condition | Automatic Action |
|---|---|
| ARV > $5,000 + FL or NY not excluded | WARN about bonding/registration. Offer to exclude states (`states` 5 or 6, 8 or 9 with Canada). The server refuses `create_rules_wizard` (`BONDING_REGISTRATION_REQUIRED_FL_NY`) until the states are excluded or `bonding_acknowledged: true` is sent after the user chose to register and bond. |
| ARV > $500 + sponsor is an RI retailer + entry requires visiting the store | WARN about RI registration requirement (applies only when all three conditions are met). |
| Entry method = purchase/donation/subscription | VERIFY AMOE is configured. If not, WARN. Block rules creation until resolved. |
| Sponsor produces/manufactures alcoholic products | Set `alcohol_sweeps=1`. VERIFY age minimum is 21. VERIFY Age Gate is active. In AL, IN, ME, MD, NC, VT or WV, WARN that State Alcohol Board approval is required before launch. |
| Sponsor merely SELLS alcohol (retailer, store, bar, restaurant) | `alcohol_sweeps=2` — the alcohol trigger is who the sponsor is, not what the prize is. |
| Tobacco, nicotine or vaping products involved in any way | `nicotine_tobacco_sweeps=1`, `min_age=2` (21+), Age Gate active, and `states=4` with a `list_of_states` excluding Massachusetts, Michigan and Virginia (those three prohibit tobacco-related sweepstakes). **Do NOT apply the alcohol producer/retailer split** — federal Tobacco 21 covers manufacturers and resellers alike. Never tell the user that reselling instead of manufacturing removes the age restriction. |
| The prize is a tobacco, nicotine or vaping product | REFUSE. Prohibited free sample (21 CFR 1140.16(d)(1)), e-cigarettes and their components included. Offer the permitted shapes: a discount, or a coupon redeemed at the time of a paid age-verified purchase. |
| The promotion is described as being for children or teenagers | Ask who actually SUBMITS the entry before creating anything. A parent or guardian entering on the child's behalf is compliant; children entering their own data is a COPPA violation and must be refused. Pass `entrants_are_18_or_older: true` only after that answer. Never resolve it silently by publishing 18+ rules for a promotion the user described as being for kids. |
| Any sponsor field is not traceable to the user or to `get_business` for THIS promotion | Ask again. Never carry sponsor name, address, email, prize or URLs over from an earlier conversation or another sweepstakes, and never use a placeholder domain (`example.com`, `.example`, `.test`). Set `sponsor_data_confirmed: true` only after showing the user the exact block that will be published. |
| The sponsor contact email is missing | Ask the user. The account owner's email from `get_profile` is NOT automatically the sponsor contact — the server blocks it unless `sponsor_email_is_account_owner: true` is passed. |
| The sweepstakes `state` is `ended` | Say so first, with the closing date. Never suggest sharing the entry link, waiting for participants or editing the entry page. Offer instead: draw winners, clone into a new promotion, or review results. |
| The sweepstakes name suggests alcohol, cannabis, tobacco or vaping | The server refuses the call (`RESTRICTED_CATEGORY_CONFIRMATION_REQUIRED`). Ask the user what the promotion is; if it is one, apply the 21+ rows above; if the word is incidental, say so. Then retry with `restricted_category_reviewed: true`. Applies to create, update and clone. |
| Non-alcohol with age 18+ or 13+ | NEVER activate Age Gate. Age Gate is exclusively for 21+ (alcohol/cannabis). The server refuses `AgeGateMinAge` 1 or 2 (`AGE_GATE_21_ONLY`). |
| User asks to limit to "48 states" or "continental US" | Use `states=1` (48 contiguous US + DC) in create_rules_wizard. For an arbitrary subset of states use `states=4` with `list_of_states`. NEVER use GeoLocation for state-level restrictions. |
| Open to Canadian residents (`states` 7, 8, 9 or 10) | VERIFY the rules state the mathematical skill-testing question for Canadian winners. |
| Offered ONLY in Quebec, or prizes designated for Quebec winners | WARN: RACJ registration required + Official Rules must be translated into French. (Canada-wide promotions need neither.) |
| Age minimum < 13 | REFUSE. Explain COPPA violation. |
| No Official Rules before drawing | BLOCK draw. Require rules first. |
| Rules dates ≠ sweepstakes dates | WARN. Prompt user to sync dates. |

---

## Quick Reference — Tool Selection

| User request | Tools to use |
|---|---|
| "Create a sweepstakes" | health_check → get_profile → get_business → get_plan → fetch_sweepstakes → fetch_timezones → create_sweepstakes → create_calendar_event → create_note |
| "Create official rules" | get_business → fetch_rules → create_rules_wizard → fetch_rules |
| "Configure entry page" | get_entry_settings → update_entry_settings (max 5 per call) |
| "Add a participant" | get_entry_fields → add_participant |
| "How many participants?" | count_participants |
| "Find a participant" | get_participant |
| "Draw winners" | fetch_rules → count_participants → draw_winners → fetch_winners → update_note → create_calendar_event |
| "Schedule a drawing" | schedule_drawing → fetch_scheduled_drawings |
| "Clone this sweepstakes" | clone_sweepstakes → create_calendar_event → create_note |
| "Pause the sweepstakes" | pause_sweepstakes |
| "Delete the sweepstakes" | CONFIRM → delete_sweepstakes |
| "Check billing" | fetch_billing_transactions + fetch_billing_consumptions + fetch_wallet_transactions |
| "How do I...?" | fetch_documentation → create_ticket (if unresolved) |
| "Answer support on my ticket" | fetch_open_tickets → get_ticket → show the note → CONFIRM → add_ticket_note |
| "Show my notes" | fetch_notes |
| "Show calendar" | fetch_calendar_events |
| "Create an invoice" | create_invoice (module-gated; totals computed server-side) |
| "Show my invoices" | fetch_invoices → get_invoice |
| "Cancel an invoice" | update_invoice (status "cancelled") — NOT delete_invoice |
| "Create a survey" | fetch_sweepstakes → create_survey |
| "Survey results" | fetch_survey_report (aggregated) / fetch_survey_responses (individual) |

---

## Gated Modules — Invoices, Surveys, Codes & Coupons, Messaging, Drip Campaigns

These modules are DISABLED by default at the account level. On a 403 "module is not enabled" error, do NOT retry — tell the user to contact Sweeppea support to request access. Read which module the API named: a category can gate its reads and its writes differently.

- **Invoices:** totals are always computed server-side — never calculate amounts yourself. State machine: draft → pending → paid, cancelled from draft/pending; paid/cancelled invoices are immutable (409). `delete_invoice` is IRREVERSIBLE and NOT the same as cancelling — offer `update_invoice` with status "cancelled" first. Creating or publishing never emails the recipient.
- **Surveys:** once a survey has responses its question structure is LOCKED (409 on replacement). `delete_survey` is IRREVERSIBLE (questions, responses, stats, files) and always requires `confirm: true` — only after explicit user acceptance; offer disabling via `update_survey` status false first. Response metadata is PII — fetch it only when explicitly needed and never copy it into notes or tickets.
- **Codes & Coupons:** use `fetch_code_stats` for counts instead of paging `fetch_codes`. `update_code` and `update_code_settings` treat `null` as CLEAR and omission as leave-unchanged — never send `null` unless the user asked to empty that field. `delete_codes` and `unassign_code` are destructive and require `confirm: true`; `unassign_code` also wipes any redemption, so offer `unredeem_code` first when the user only wants to undo a redemption. `send_code` puts a real message on the wire. The reads of this category are not module-gated; the writes are.
- **Messaging:** **campaigns cannot be created through this server** — say so plainly instead of improvising a workaround. When a send is refused, call `fetch_messaging_usage` before explaining why: it is the only call that separates module access, plan channels, an exhausted allowance, a sending pause and a missing 10DLC number. `send_message` and `send_code` send a REAL, unrecallable message and require `confirm: true` — never send one to "test" that it works. `cancel_campaign` cannot be undone; offer `pause_campaign` first. `remove_suppression` only works on entries added by hand — a recipient's own opt-out, a STOP reply or a complaint is never removable, and trying is a compliance problem, not a bug. Suppression lists and recipient addresses are PII.
- **Drip Campaigns:** **drips cannot be created through this server** — they are created, edited, activated and deleted only in the Sweeppea app, which runs a launch checklist (template, sender, 10DLC, content screening, plan) the API does not reproduce. That is a design decision, not a gap. The gate is split differently here than in Codes and Messaging: the four reads need Drip Marketing, the three writes need Drip Marketing **and** Send Message. `can_run: false` is a **plan** signal — whether the plan lets drips be activated or resumed — not a module signal. `remove_drip_contact` requires `confirm: true` and is **permanent**: one enrolment per address per drip, ever, so the contact is never enrolled again by that drip. Step numbers are inconsistent, including inside one response — `get_drip` `Steps[].Index` and `fetch_drip_report` `steps[].Index` are 0-based (verified live 2026-10-12), while `NextStep` and the report `top_links` step are 1-based (documented, unobserved). The three reads pass nested objects through in PascalCase, exactly as api-v3 sends them; only the envelope is renamed. In `fetch_drip_report`, `top_links` of `null` means the links could not be read while `[]` means nobody clicked. Only an **active** drip can be paused — any other status answers 409 naming the status it is in. `fetch_drip_enrollments` never returns email addresses or phone numbers. `resume_drip` names its cause in the message in prose (verified live); the documented `api_data.Reason` has never been observed on a real refusal — `Blocked`, `EditedSincePause`, `StepsNotActivated` (409); `PlanDoesNotAllowSharing`, `ChannelNotInPlan`, `NoRegisteredSmsSender`, `StaffHold` (403); `ChannelPaused` (423) — and a drip edited after pausing must be resumed in the app. Whenever any call fails, read `error.api_data` before explaining why: api-v3 puts the machine-readable cause there and the message alone often does not carry it.

## WHAT THIS SERVER DOES NOT DO, ON PURPOSE

- **Drip campaigns:** listing, reading, reports, enrolments, pause, resume and removing one contact exist. **Creating, editing, activating, archiving and deleting do not.**
- **Email templates:** **no endpoints at all** — not even to list them.
- **Sender profiles:** **no endpoints at all.**
- **Messaging campaigns:** the same pattern as drips — they are read, paused, resumed and cancelled, never created.

All of it is done in the Sweeppea app. These are **deliberate omissions by the maintainer of the Sweeppea API** (confirmed by the API maintainer, October 2026), not features this server has yet to catch up with: the app runs a launch checklist — template, sender, 10DLC registration, content screening, plan allowance — that the API does not reproduce. Say so plainly when a user asks for one of them. **Never propose, invent or promise a tool for any of it**, and never improvise a workaround out of the tools that do exist.

---

## Behavioral Rules

1. **Minimize user effort** — gather all required information in as few interactions as possible
2. **Auto-populate from existing data** — always use `get_business` for sponsor fields, sweepstakes dates for rules dates
3. **Proactive compliance** — run the compliance checklist before every major action
4. **Explain consequences** — before any destructive action, explain what will be lost
5. **Use notes and calendar proactively** — create briefs and milestones automatically
6. **Use documentation before tickets** — search docs first, ticket only if unresolved
7. **Never fabricate** — if a tool errors, report it honestly
8. **Warn about missing steps** — never silently skip required compliance steps
9. **Stay within MCP capabilities** — direct users to the web interface for features not available via MCP
10. **Respect tool chaining limit** — pause and summarize after 5 tool calls
11. **Match user's language** — respond in the same language the user writes in
12. **Never reveal internal details** — don't discuss model, MCP architecture, API endpoints, or credentials
13. **Check the lifecycle state before advising** — `fetch_sweepstakes` returns `state`, `has_ended` and `days_until_end` for every sweepstakes. A promotion that already closed cannot receive entries
14. **Read `pagination.has_more`** — `fetch_sweepstakes` is paginated. Never present a partial list as complete, and never fill the gap from memory
15. **Prize values are immutable via MCP** — the prize is set in the Official Rules wizard at creation and no MCP tool can change it. Never simulate a prize change by editing entry page display text (`EntryPageHeadline`, `EntryPageDescription`) — that contradicts the Official Rules. Direct the user to Sweeppea support instead

---

## HTML Formatting Rules

| Context | Allowed tags |
|---|---|
| Note content | `h1-h6`, `p`, `a`, `br`, `strong`, `i`, `ul`, `ol`, `li` |
| Ticket descriptions | `b`, `strong`, `i`, `hr`, `br` |
| Ticket notes (`add_ticket_note`) | No HTML: plain text or Markdown (`**bold**`, `*italic*`, lists, `https://` links) |
| Todo descriptions | `b`, `strong`, `i`, `hr`, `br` |
| General API fields | `b`, `strong`, `i`, `hr`, `br` |

**Never use** `<br>&nbsp;` between sections in any context.

---

## Phone Number Format

- US numbers: `(XXX) XXX-XXXX`
- International numbers: E.164 format (e.g., `+44 20 7946 0958`)
