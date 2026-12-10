# Rules Tools

> **Category:** Rules | **Tools:** 5 | **Auth required:** Yes

Create and manage Official Rules documents. Every legally compliant sweepstakes in the United States **must have Official Rules**. Without rules, the promotion is legally unprotected.

---

## fetch_rules

Get all official rules documents for a sweepstakes.

**Parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `sweepstakes_token` | string | Yes | UUID of the sweepstakes |

**Returns:** List of rules documents (primary and secondary) with token, title, primary status, and creation date.

**CRITICAL:** Always call `fetch_rules` before creating new rules. If primary rules already exist, new rules will be **secondary** (not displayed on the Entry Page or assigned to the short URL). The user can change primary status in the app under Official Rules.

---

## create_rules_wizard

Generate complete Official Rules via a 14-step wizard. Complete HTML rules are generated server-side. **This is the primary and recommended method for creating rules.**

**Required Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `sweepstakes_token` | string | UUID of the sweepstakes |
| `arv` | number | `1` = ARV ≥ $5,000 (requires bonding/registration for FL/NY), `2` = ARV < $5,000 |
| `nicotine_tobacco_sweeps` | number | `1` = the promotion involves tobacco, nicotine or vaping products, `2` = No. **No producer/retailer distinction:** federal Tobacco 21 sets 21 for every tobacco and nicotine product, so a store that merely sells vapes is `1`. When `1`: `min_age` must be `2` (21+) and `states` must be `4` with a `list_of_states` excluding Massachusetts, Michigan and Virginia, which prohibit tobacco-related sweepstakes. Separately, the prize may never be the product itself (free sample ban, 21 CFR 1140.16(d)(1)) — a discount or a coupon redeemed at a paid age-verified purchase is permitted. Used by the MCP guardrail; not sent to the API |
| `sponsor_data_confirmed` | boolean | Must be `true`. Asserts you showed the user the exact sponsor block that will be printed in the public Official Rules and they approved it. Sponsor data comes from the user or `get_business` — never from an earlier conversation |
| `alcohol_sweeps` | number | `1` = the SPONSOR produces/manufactures alcoholic products, `2` = No. Only producers/manufacturers count — a retailer, store, bar or restaurant that merely sells alcohol is `2`. The trigger is who the sponsor is, not what the prize is (a brewery giving away concert tickets is `1`). When `1`, `min_age` must be `2` (21+) |
| `sweepstakes_name` | string | Official name (6–60 characters) |
| `start_date` | string | `YYYY-MM-DD` — must match sweepstakes config |
| `start_time` | string | `HH:MM` (24-hour) — must match sweepstakes config |
| `start_timezone` | string | IANA timezone identifier (e.g., `America/New_York`) |
| `end_date` | string | `YYYY-MM-DD` — must match sweepstakes config |
| `end_time` | string | `HH:MM` (24-hour) — must match sweepstakes config |
| `end_timezone` | string | IANA timezone identifier |
| `prize_description` | string | Detailed prize description (max 5,000 chars) |
| `prize_include_travel` | boolean | Prize includes travel (triggers travel-specific disclosures) |
| `prize_is_vehicle` | boolean | Prize is a vehicle (triggers vehicle-specific disclosures) |
| `prize_value` | number | Total combined ARV in USD (no $ symbol, numeric only, must be > 0) |
| `entry_period_selector` | number | `1` = Single drawing at conclusion, `2` = Multiple/periodic drawings |
| `sponsor_name` | string | Full legal name of the sponsor (use `get_business` data) |
| `sponsor_address` | string | Sponsor street address (use `get_business` data) |
| `sponsor_city` | string | Sponsor city (use `get_business` data) |
| `sponsor_state` | string | Sponsor state abbreviation (use `get_business` data) |
| `sponsor_zip_code` | string | Sponsor ZIP code (use `get_business` data) |
| `method_of_entry` | number | `1`=Website, `2`=SMS, `3`=Social, `4`=Other, `5`=Purchase, `6`=Donation, `7`=Subscription, `8`=Purchase+Website |
| `min_age` | number | `1`=18+, `2`=21+, `3`=13+. Must be `2` whenever `alcohol_sweeps=1` or `nicotine_tobacco_sweeps=1`. Not the same enum as `AgeGateMinAge` in `update_entry_settings` (there 1=13+, 2=18+, 3=21+) |
| `sponsor_email_is_account_owner` | boolean | Set `true` only when the user confirmed the account owner's own email is the sponsor contact to publish. The server blocks a `sponsor_email` equal to the account profile email until you do |
| `states` | number | Geographic eligibility: `1`=48 contiguous US + DC, `2`=50 US + DC, `3`=50 US + DC + US Virgin Islands + Puerto Rico, `4`=specific states (requires `list_of_states`), `5`=50 US + DC excluding FL and NY, `6`=50 US + DC excluding FL, NY and RI, `7`=50 US + DC + Canada, `8`=50 US + DC + Canada excluding FL and NY, `9`=50 US + DC + Canada excluding FL, NY and RI, `10`=Canada only. Values 5, 6, 8 and 9 exist to avoid the registration/bonding requirements of FL, NY and RI |
| `privacy_policy_url` | string | Valid URL (must start with `https://`) to sponsor's privacy policy |
| `sweeppea_entry_page` | number | `1`=Sweeppea-hosted entry page, `2`=Custom entry page, `3`=No digital entry page |

**Conditional Parameters:**

| Parameter | Required when | Description |
|---|---|---|
| `winner_drawing_date` | `entry_period_selector=1` | Date of the single drawing (`YYYY-MM-DD`) |
| `winners_to_draw` | `entry_period_selector=1` | Number of winners to draw |
| `entry_period_items` | `entry_period_selector=2` | Array of multiple entry periods |
| `social_media_entry_description` | `method_of_entry=3` | How social media entry works |
| `other_description` | `method_of_entry=4` | Description of the "other" entry method |
| `list_of_states` | `states=4` | Array of US state names (e.g. `"Texas"`) |
| `bonding_acknowledged` | prize over USD 5,000 with FL or NY eligible | `true` only after the user was told about Florida and New York registration and bonding and chose to keep those states eligible. Never sent to the API. |
| `custom_entry_page` | `sweeppea_entry_page=2` | URL of the custom entry page |

**Auto-populated from prior steps:**
- Sponsor name/address/city/state/ZIP → use `get_business` data
- Start/end dates and times → use data from `create_sweepstakes`
- Sweepstakes name → use the name from sweepstakes creation

**Automatic compliance built into the wizard:**
- "No Purchase Necessary" statement (when applicable)
- "Void Where Prohibited" statement
- Tax disclosure (IRS Form 1099-MISC language, included automatically — applies to prizes of US$2,000 or more per winner)
- Alcohol industry clauses (when `alcohol_sweeps=1`)
- AMOE language (automatically generated based on `method_of_entry` — the AMOE URL is NOT the entry page URL)

**Server-side checks (refused before reaching the API, since v1.24.0):**

| Error code | When |
|---|---|
| `BONDING_REGISTRATION_REQUIRED_FL_NY` | `prize_value` over 5,000 and Florida or New York residents can enter (`states` 1, 2, 3, 7, or 4 with either state listed). Exclude them with `states` 5 or 6 (8 or 9 with Canada), or set `bonding_acknowledged: true` after telling the user. |
| `PRIZE_VALUE_INCONSISTENT_WITH_ARV` | `arv=1` with `prize_value` below 5,000, or `arv=2` with 5,000 or more. |
| `PRIVACY_POLICY_NOT_HTTPS` | `privacy_policy_url` does not start with `https://`. |
| `ILLEGAL_LOTTERY_NO_AMOE`, `ALCOHOL_AGE_GATE_REQUIRED`, `NICOTINE_*` | The legal floor, unchanged: see the AI agent guide. |

**Critical rules:**
- Always set `rules_language` to `"en"`. The wizard generates ALL legal text server-side using certified legal templates. NEVER compose, write, or modify rules language yourself.
- The AMOE URL is handled automatically by the wizard. Do NOT use the sweepstakes entry page URL as the AMOE URL — they are separate pages.
- Age Gate should ONLY be activated (via `update_entry_settings`) when `min_age=2` (21+). NEVER activate Age Gate for 18+ or 13+.
- To restrict geographic eligibility by state, use the `states` parameter (options 1–10). NEVER use GeoLocation entry page settings for state-level restrictions.
- When the promotion is open to Canadian residents (`states` 7, 8, 9 or 10), the rules must state that Canadian winners answer a mathematical skill-testing question to receive the prize. If the promotion is offered ONLY in Quebec (or has prizes designated for Quebec winners), RACJ registration and a French translation of the rules are required; Canada-wide promotions need neither.

---

## create_rule

Create a manual rules document with custom HTML content. Use only when the wizard does not meet your needs (e.g., highly customized legal language).

**Legal bypass warning:** this tool publishes a free-form document WITHOUT the wizard's legal safeguards (AMOE enforcement, 21+ alcohol gate, COPPA, state eligibility clauses). Always prefer `create_rules_wizard`. AI agents must never compose or modify the legal language themselves, must require explicit user confirmation before publishing (as with `delete_*` tools), and must confirm the document was prepared or reviewed by the user or their counsel.

**Parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `sweepstakes_token` | string | Yes | UUID of the sweepstakes |
| `title` | string | Yes | Document title (max 100 chars) |
| `document_content` | string | Yes | Full HTML rules content (max 1,000,000 chars) |
| `confirm` | boolean | Yes | Must be `true` (since v1.24.0). Assert it only after the user explicitly approved publishing THIS document, prepared or reviewed by them or their counsel. The server refuses the call without it. |

**Warning:** Secondary rules warning applies — call `fetch_rules` first.

**Placeholder domains are refused (since v1.24.0):** a document containing `example.com`, `.example`, `.test` or `.invalid` is rejected with `PLACEHOLDER_DOMAIN_IN_RULES`. Those names are reserved (RFC 2606 and 6761) and can never resolve, and the Official Rules send participants to them.

---

## update_rule

Update an existing official rules document. Supports partial updates.

**Parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `sweepstakes_token` | string | Yes | UUID of the sweepstakes |
| `rules_token` | string | Yes | UUID of the rules document to update |
| `title` | string | No | New title |
| `document_content` | string | No | New full HTML content |
| `abbreviated_rules_shopify` | string | No | Abbreviated rules for Shopify integration |
| `confirm` | boolean | When replacing content | Must be `true` whenever `document_content` or `abbreviated_rules_shopify` is sent (since v1.24.0). A title-only change does not need it. The same placeholder-domain check as `create_rule` applies. |

**Use when:** Correcting dates, prize descriptions, or sponsor information after creation.

**Legal bypass warning:** replacing `document_content` swaps a legally valid document for free-form HTML that bypasses every wizard safeguard. AI agents must never compose the replacement themselves and must require explicit user confirmation first (as with `delete_*` tools).

---

## delete_rule

**DESTRUCTIVE — IRREVERSIBLE.** Permanently delete an official rules document.

**Parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `sweepstakes_token` | string | Yes | UUID of the sweepstakes |
| `rules_token` | string | Yes | UUID of the rules document to delete |
| `confirm` | boolean | Yes | Must be `true`. Assert it only after the user explicitly confirmed THIS deletion, having been told what is lost. The server rejects the call without it. |

**CRITICAL:** Always ask for explicit user confirmation. Deleting the primary rules document means the sweepstakes no longer has legally required rules.

---

## Compliance Checklist for Rules

Before finalizing rules, verify:

- [ ] Sponsor name and address match `get_business` data
- [ ] Start/end dates match the sweepstakes configuration exactly
- [ ] Prize description is detailed and includes quantity per winner
- [ ] ARV is stated for each prize
- [ ] Eligibility states are correct and complete
- [ ] Entry method matches the configured entry page
- [ ] Privacy Policy URL is valid and uses `https://`
- [ ] "No Purchase Necessary" statement included (if applicable)
- [ ] "Void Where Prohibited" statement included
- [ ] Minimum age is correct (13, 18, or 21)
- [ ] Tax disclosure included when the prize ARV requires IRS reporting (confirm the current threshold — do not assume a specific figure)

---

## ARV Compliance Warnings

| Condition | Action Required |
|---|---|
| ARV > $5,000 + open to FL residents | Register and bond in Florida (file at least 7 days before the start date), OR exclude Florida |
| ARV > $5,000 + open to NY residents | Register and bond in New York (file at least 30 days before the start date), OR exclude New York |
| ARV > $500 + sponsor is a retailer with a physical location in RI + entry requires visiting the store (all three conditions) | Register in Rhode Island, OR exclude Rhode Island |
