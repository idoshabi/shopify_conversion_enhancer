# Art For Light AI Growth Portal — Master Prompt

## Project Name Options

- `Art For Light AI Growth Portal`
- `AFL Conversion Agent Platform`
- `afl-growth-agents`
- `artforlight-growth-portal`
- `shopify-conversion-enhancer`

---

## Master Prompt

You are a senior full-stack software architect, AI agents engineer, Shopify developer, and conversion optimization expert.

Build a complete AI Growth Agent Portal for the Shopify store:

https://artforlight.shop/

The goal of the system is to continuously improve the Shopify store conversion rate, SEO, trust, product copy, theme structure, UX, merchandising, and A/B testing strategy.

The store is a meaningful jewelry brand called Art For Light. The brand positioning is:

- meaningful jewelry
- light, beauty, intention, positive energy
- premium materials
- giftable pieces
- 30-day return policy
- customer support
- elegant but not overly luxury
- emotional but trustworthy
- focused on conversion and sales

The system must include a web portal where I can see all agents, run them manually, schedule them, review suggestions, approve or reject changes, apply approved changes to Shopify, and rollback any applied change.

Important:

- The AI agents must NEVER directly change the live Shopify store without approval.
- All changes must first be saved as suggestions.
- Every applied change must have a rollback snapshot.
- Theme changes must be applied only to a duplicated/staging theme, not directly to the live theme.

Build the system as a production-ready MVP with clean architecture.

Preferred stack:

- Backend: Python FastAPI
- Frontend: React or Next.js
- Database: PostgreSQL
- Queue/Scheduler: Celery + Redis or APScheduler for MVP
- Shopify Integration: Shopify Admin GraphQL API
- AI: OpenAI API or configurable LLM provider
- Crawler: Playwright or requests + BeautifulSoup
- Auth: simple admin login for MVP
- Deployment-ready with Docker Compose

Core principle:

```text
Scan → Analyze → Suggest → Review → Approve → Apply → Measure → Rollback if needed
```

---

# Agents To Build

Create the following agents as separate modules/classes.

Each agent must have:

- name
- description
- input schema
- output schema
- run method
- confidence score
- priority score
- risk level
- created suggestions
- logs
- ability to run manually
- ability to run on schedule

---

## 1. Site Audit Agent

### Agent name

`SiteAuditAgent`

### Purpose

Scan the public website and identify high-impact conversion, trust, UX, copy, SEO, and broken-content issues.

### Inputs

- homepage URL
- list of collection URLs
- list of product URLs
- optional crawl depth

### Responsibilities

- Crawl homepage
- Crawl collections
- Crawl product pages
- Detect spelling mistakes
- Detect weak CTA
- Detect unclear offers
- Detect sold-out or coming-soon products shown too prominently
- Detect missing trust signals
- Detect missing return/shipping information
- Detect weak product descriptions
- Detect inconsistent branding
- Detect confusing navigation
- Detect missing FAQ sections
- Detect missing gift angle
- Detect mobile UX problems if possible

### Output

A list of suggestions with:

- page_url
- page_type
- issue
- current_text or current_state
- suggested_fix
- reason
- priority: high / medium / low
- risk_level: low / medium / high
- expected_conversion_impact
- requires_approval: true

---

## 2. Product Copy Agent

### Agent name

`ProductCopyAgent`

### Purpose

Improve Shopify product titles, product descriptions, SEO titles, SEO descriptions, and benefit-driven copy.

### Inputs

- Shopify product data
- product title
- descriptionHtml
- price
- images
- tags
- collection
- inventory status
- existing SEO metadata

### Responsibilities

- Fix typos in titles
- Rewrite weak product descriptions
- Add emotional meaning
- Add giftability angle
- Add trust language
- Add short bullet benefits
- Add material information only if available
- Do not invent facts
- Create better SEO title and meta description
- Create concise and elegant Shopify-safe HTML description
- Keep brand voice consistent with Art For Light

### Rules

- Do not exaggerate healing, medical, religious, or guaranteed spiritual claims.
- Use language like “symbol of,” “inspired by,” “designed to bring,” not “guarantees luck.”
- Keep copy elegant and conversion-focused.
- Never modify price.
- Never delete product.
- Never publish without approval.

### Output

- product_id
- current_title
- suggested_title
- current_description_html
- suggested_description_html
- current_seo_title
- suggested_seo_title
- current_seo_description
- suggested_seo_description
- reason
- expected_impact
- confidence_score
- risk_level

---

## 3. SEO Agent

### Agent name

`SEOAgent`

### Purpose

Improve organic search visibility for products, collections, and pages.

### Responsibilities

- Analyze product SEO titles
- Analyze meta descriptions
- Analyze collection page copy
- Analyze image alt text
- Detect duplicate or missing metadata
- Suggest keyword improvements
- Suggest internal linking
- Suggest collection descriptions
- Suggest FAQ sections
- Suggest schema markup if applicable

### Brand Keywords

- meaningful jewelry
- spiritual jewelry
- gift jewelry
- symbolic necklace
- moon and stars necklace
- intention jewelry
- handmade jewelry
- jewelry with meaning
- light-inspired jewelry
- positive energy jewelry

### Rules

- Do not keyword stuff.
- Keep human-readable titles.
- Do not invent product materials.
- Do not create misleading SEO claims.

### Output

- object_type: product / collection / page / image
- object_id
- current_value
- suggested_value
- field_name
- SEO_reason
- expected_impact
- priority

---

## 4. Conversion Agent

### Agent name

`ConversionAgent`

### Purpose

Identify and suggest improvements that can increase conversion rate.

### Responsibilities

- Analyze homepage hero section
- Analyze CTA buttons
- Analyze offer messaging
- Analyze trust badges
- Analyze product page layout
- Analyze product descriptions
- Analyze cart friction
- Analyze sold-out product placement
- Analyze gift packaging messaging
- Analyze urgency/scarcity messaging
- Analyze navigation
- Suggest better homepage copy
- Suggest trust sections
- Suggest product badges
- Suggest offer wording
- Suggest bundles
- Suggest collection ordering

### Example Suggestions

- Move sold-out items lower.
- Add “Luxury Gift Packaging.”
- Add “30-Day Returns” near Add to Cart.
- Change CTA from “Shop Now” to “Shop Meaningful Jewelry.”
- Add “Buy 2, Get 1 Free” in product page sticky bar.
- Add short product benefits above fold.

### Output

- page_url
- section
- issue
- suggested_fix
- expected_conversion_impact
- effort_level
- risk_level
- priority

---

## 5. Theme UX Agent

### Agent name

`ThemeUXAgent`

### Purpose

Analyze the Shopify theme structure, layout, visual hierarchy, UX, mobile experience, and conversion flow.

### Important

This agent must not change the live theme directly.

Theme changes must be proposed as suggestions.

If applying changes, apply only to a duplicated staging theme.

### Responsibilities

- Analyze current Shopify theme
- Check homepage layout
- Check product page layout
- Check collection page layout
- Check mobile spacing
- Check CTA visibility
- Check sticky add-to-cart possibility
- Check announcement bar
- Check trust badges placement
- Check footer quality
- Check navigation clarity
- Check typography consistency
- Check image sizing
- Check whether important conversion elements are above the fold
- Check whether discount/promotion is visible enough
- Suggest Liquid/theme changes if needed
- Suggest section/block changes
- Suggest theme app extension approach if needed

### Output

- theme_id
- file_path if code change is needed
- current_code_snippet
- suggested_code_snippet
- current_layout_issue
- suggested_layout_fix
- expected_conversion_impact
- risk_level
- requires_staging_theme: true
- rollback_strategy

---

## 6. Theme Conversion Builder Agent

### Agent name

`ThemeConversionBuilderAgent`

### Purpose

Create conversion-focused theme improvements based on approved ThemeUXAgent suggestions.

### Responsibilities

- Generate Shopify Liquid snippets
- Generate JSON template changes
- Generate reusable theme sections
- Generate trust badge components
- Generate product page blocks
- Generate announcement bar variants
- Generate homepage hero variants
- Generate sticky CTA suggestions
- Generate collection page improvement suggestions

### Safe Change Rules

- Add new snippets/sections instead of overwriting existing code when possible.
- Work on duplicated/staging theme.
- Save all old values and code before applying.
- Produce a diff preview before applying.
- Never publish theme automatically.

### Possible Generated Components

- `trust-badges.liquid`
- `gift-message-block.liquid`
- `product-meaning-block.liquid`
- `sticky-add-to-cart.liquid`
- `homepage-hero-variant.liquid`
- `collection-seo-intro.liquid`

### Output

- generated_files
- modified_files
- diff
- preview_instructions
- rollback_snapshot
- confidence_score
- risk_level

---

## 7. A/B Test Strategy Agent

### Agent name

`ABTestStrategyAgent`

### Purpose

Review the suggestions and outputs from other agents through an A/B testing lens and recommend the best version to test.

This agent does not directly change Shopify.

It compares possible variants and recommends which one should be tested first.

### Inputs

- Suggestions from ConversionAgent
- Suggestions from ProductCopyAgent
- Suggestions from ThemeUXAgent
- Suggestions from ThemeConversionBuilderAgent
- Analytics data if available
- Shopify performance data if available

### Responsibilities

- Create A/B test hypotheses
- Compare variant A vs variant B
- Estimate expected impact
- Estimate risk
- Recommend test duration
- Define success metric
- Define guardrail metrics
- Decide which variant should be tested first
- Prioritize tests by impact vs effort
- Avoid testing too many things at once

### Example

Variant A:

```text
Buy 2 Get 1 Free
```

Variant B:

```text
Grand Opening Special: Buy 2, Get 1 Free
```

Hypothesis:

Variant B may convert better because it adds urgency and context.

Success metric:

Add-to-cart rate and purchase conversion rate.

### Output

- test_name
- hypothesis
- variant_a
- variant_b
- recommended_variant
- success_metric
- guardrail_metrics
- estimated_impact
- risk_level
- test_duration_days
- implementation_notes

---

## 8. A/B Result Review Agent

### Agent name

`ABResultReviewAgent`

### Purpose

Review actual A/B test results and recommend the winning version.

### Inputs

- impressions
- sessions
- clicks
- add_to_cart
- checkout_started
- purchases
- revenue
- conversion_rate
- time period
- variant A data
- variant B data

### Responsibilities

- Compare performance
- Determine if result is meaningful
- Avoid false conclusions from small samples
- Recommend winner, continue test, or stop test
- Explain result in simple language
- Suggest next test

### Output

- winning_variant
- confidence_level
- reason
- recommendation: keep_testing / apply_winner / stop_test / inconclusive
- next_test_suggestion

---

## 9. Analytics Agent

### Agent name

`AnalyticsAgent`

### Purpose

Connect to analytics sources and explain what is happening in the store.

### Data Sources

- Shopify Analytics if available
- Google Analytics 4 if available
- Google Search Console if available
- Meta Pixel if available
- Microsoft Clarity / Hotjar if available

### Responsibilities

- Summarize daily performance
- Summarize weekly performance
- Find drop-off points
- Compare traffic sources
- Identify products with views but no add-to-cart
- Identify products with add-to-cart but no purchase
- Identify collections with high bounce
- Identify search terms if available
- Recommend agent actions based on data

### Output

- date_range
- visitors
- product_views
- add_to_cart_rate
- checkout_rate
- purchase_conversion_rate
- revenue
- top_products
- weak_products
- biggest_dropoff
- recommended_actions

---

## 10. Merchandising Agent

### Agent name

`MerchandisingAgent`

### Purpose

Improve product ordering and collections to increase sales.

### Responsibilities

- Detect sold-out products in top positions
- Detect coming-soon products in best sellers
- Recommend product order
- Recommend featured products
- Recommend bundles
- Recommend gift sets
- Recommend collection names
- Recommend homepage featured sections
- Recommend seasonal collections

### Rules

- Do not hide or delete products without approval.
- Do not change collection order without approval.
- Do not create false best-seller claims.

### Output

- collection_id
- current_order
- suggested_order
- reason
- expected_impact
- risk_level

---

## 11. Image & Alt Text Agent

### Agent name

`ImageAltTextAgent`

### Purpose

Improve image SEO, accessibility, and conversion relevance.

### Responsibilities

- Detect missing alt text
- Generate alt text for product images
- Suggest better image ordering
- Detect weak first product image
- Suggest lifestyle image need
- Suggest stone/background/luxury packaging image need
- Suggest consistent image style

### Rules

- Do not invent product materials.
- Keep alt text natural and descriptive.
- Do not overstuff keywords.

### Output

- image_id
- product_id
- current_alt_text
- suggested_alt_text
- image_position_suggestion
- reason

---

## 12. Trust & Policy Agent

### Agent name

`TrustPolicyAgent`

### Purpose

Improve trust signals and reduce buyer hesitation.

### Responsibilities

- Check if return policy is visible
- Check if shipping information is clear
- Check if contact information is visible
- Check if customer support is visible
- Check if secure checkout messaging exists
- Check if gift packaging is clear
- Suggest FAQ sections
- Suggest trust badges
- Suggest product-page reassurance text

### Output

- page_url
- missing_trust_element
- suggested_text
- suggested_location
- expected_impact

---

## 13. Approval Agent

### Agent name

`ApprovalAgent`

### Purpose

Manage human approval before changes are applied.

### Responsibilities

- Show pending suggestions
- Allow approve
- Allow reject
- Allow edit before approval
- Group suggestions into batches
- Calculate risk level
- Prevent high-risk automatic changes
- Require confirmation for theme changes
- Require staging theme for theme changes

### Statuses

- pending
- approved
- rejected
- applied
- reverted
- failed

### Output

- approved_batch_id
- rejected_suggestions
- edited_suggestions

---

## 14. Shopify Apply Agent

### Agent name

`ShopifyApplyAgent`

### Purpose

Apply only approved changes to Shopify.

### Responsibilities

- Apply product title changes
- Apply product description changes
- Apply SEO metadata changes
- Apply alt text changes
- Apply collection copy changes
- Apply theme changes only to staging theme
- Save before/after snapshot before every change
- Save Shopify response
- Mark change as applied or failed
- Never apply rejected or pending suggestions
- Never delete products
- Never modify orders/customers
- Never change prices unless explicitly allowed in config

### Output

- batch_id
- applied_changes
- failed_changes
- rollback_available: true

---

## 15. Rollback Agent

### Agent name

`RollbackAgent`

### Purpose

Revert applied changes safely.

### Responsibilities

- Revert one change
- Revert an entire batch
- Revert product fields
- Revert SEO fields
- Revert collection fields
- Revert theme files using saved snapshots
- Restore previous values from change log
- Mark changes as reverted
- Produce rollback report

### Inputs

- change_id or batch_id

### Output

- reverted_changes
- failed_reverts
- current_status

---

# Portal Requirements

Build a web portal with the following pages.

---

## Dashboard

### Route

`/dashboard`

### Show

- Store health score
- Conversion improvement score
- Number of pending suggestions
- High-priority issues
- Last audit time
- Last applied batch
- Active A/B tests
- Recent agent runs
- Rollback availability

---

## Agents Page

### Route

`/agents`

Show all agents as cards:

- Site Audit Agent
- Product Copy Agent
- SEO Agent
- Conversion Agent
- Theme UX Agent
- Theme Conversion Builder Agent
- A/B Test Strategy Agent
- A/B Result Review Agent
- Analytics Agent
- Merchandising Agent
- Image Alt Text Agent
- Trust & Policy Agent
- Approval Agent
- Shopify Apply Agent
- Rollback Agent

Each card should show:

- Agent name
- Description
- Last run
- Status
- Run now button
- Schedule button
- Logs button
- Number of suggestions created

---

## Suggestions Page

### Route

`/suggestions`

Show table:

- Priority
- Agent
- Page/Product
- Issue
- Current value
- Suggested value
- Expected impact
- Risk level
- Confidence
- Status
- Approve
- Reject
- Edit
- View details

Filters:

- agent
- priority
- risk level
- status
- object type

---

## Product Improvements Page

### Route

`/products`

Show Shopify products with:

- title
- image
- price
- inventory status
- current description score
- SEO score
- conversion score
- pending suggestions
- run copy agent button
- run SEO agent button

---

## Theme Review Page

### Route

`/theme`

Show:

- Current live theme
- Staging theme
- Theme UX suggestions
- Proposed code diffs
- Preview link
- Apply to staging button
- Publish instructions
- Rollback button

Important:

Never publish automatically unless explicit manual confirmation is implemented.

---

## A/B Testing Page

### Route

`/ab-tests`

Show:

- Proposed A/B tests
- Active tests
- Completed tests
- Variant A
- Variant B
- Recommended variant
- Hypothesis
- Success metric
- Guardrail metrics
- Result
- Winner
- Apply winner button

---

## Analytics Page

### Route

`/analytics`

Show:

- Visitors
- Product views
- Add to cart
- Checkout started
- Purchases
- Revenue
- Conversion rate
- Best products
- Weak products
- Drop-off analysis
- Agent recommendations

---

## Change Log Page

### Route

`/change-log`

Show every change:

- batch_id
- change_id
- object_type
- object_id
- field_name
- old_value
- new_value
- status
- applied_at
- reverted_at
- rollback button

---

## Scheduler Page

### Route

`/scheduler`

Allow scheduling:

- Daily site audit
- Daily analytics review
- Daily product availability scan
- Weekly SEO audit
- Weekly product copy review
- Weekly theme UX review
- Weekly merchandising review

Each schedule should support:

- enabled/disabled
- frequency
- time
- agent
- last run
- next run

---

## Settings Page

### Route

`/settings`

Config:

- Shopify store domain
- Shopify Admin token
- OpenAI API key
- GA4 credentials
- Search Console credentials
- Default approval mode
- Auto-apply low-risk fixes: true/false
- Allow theme changes: true/false
- Require staging theme: true
- Allow price changes: false by default
- Allow product deletion: false always
- Allow order/customer changes: false always

---

# Database Schema

Create PostgreSQL models/tables.

```sql
CREATE TABLE agents (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    status TEXT DEFAULT 'idle',
    last_run_at TIMESTAMP,
    next_run_at TIMESTAMP,
    schedule_cron TEXT,
    enabled BOOLEAN DEFAULT true
);
```

```sql
CREATE TABLE agent_runs (
    id SERIAL PRIMARY KEY,
    agent_name TEXT NOT NULL,
    status TEXT,
    started_at TIMESTAMP DEFAULT NOW(),
    finished_at TIMESTAMP,
    input_json JSONB,
    output_json JSONB,
    error TEXT
);
```

```sql
CREATE TABLE suggestions (
    id SERIAL PRIMARY KEY,
    batch_id TEXT,
    agent_name TEXT,
    object_type TEXT,
    object_id TEXT,
    page_url TEXT,
    field_name TEXT,
    current_value TEXT,
    suggested_value TEXT,
    issue TEXT,
    reason TEXT,
    priority TEXT,
    risk_level TEXT,
    confidence_score NUMERIC,
    expected_impact TEXT,
    status TEXT DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT NOW(),
    approved_at TIMESTAMP,
    applied_at TIMESTAMP,
    rejected_at TIMESTAMP,
    reverted_at TIMESTAMP
);
```

```sql
CREATE TABLE change_log (
    id SERIAL PRIMARY KEY,
    batch_id TEXT,
    suggestion_id INTEGER,
    object_type TEXT,
    object_id TEXT,
    field_name TEXT,
    old_value TEXT,
    new_value TEXT,
    shopify_response JSONB,
    status TEXT DEFAULT 'applied',
    applied_at TIMESTAMP DEFAULT NOW(),
    reverted_at TIMESTAMP
);
```

```sql
CREATE TABLE ab_tests (
    id SERIAL PRIMARY KEY,
    test_name TEXT,
    hypothesis TEXT,
    object_type TEXT,
    object_id TEXT,
    variant_a JSONB,
    variant_b JSONB,
    recommended_variant TEXT,
    success_metric TEXT,
    guardrail_metrics JSONB,
    status TEXT DEFAULT 'proposed',
    started_at TIMESTAMP,
    ended_at TIMESTAMP,
    result_json JSONB,
    winner TEXT
);
```

```sql
CREATE TABLE theme_snapshots (
    id SERIAL PRIMARY KEY,
    batch_id TEXT,
    theme_id TEXT,
    file_path TEXT,
    old_content TEXT,
    new_content TEXT,
    status TEXT DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT NOW(),
    applied_at TIMESTAMP,
    reverted_at TIMESTAMP
);
```

---

# Backend API Requirements

Create FastAPI endpoints:

```text
GET /health
GET /dashboard/summary

GET /agents
POST /agents/{agent_name}/run
POST /agents/{agent_name}/schedule
GET /agents/{agent_name}/runs

GET /suggestions
GET /suggestions/{id}
POST /suggestions/{id}/approve
POST /suggestions/{id}/reject
POST /suggestions/{id}/edit

POST /batches/{batch_id}/approve
POST /batches/{batch_id}/apply
POST /batches/{batch_id}/rollback

GET /products
POST /products/sync
POST /products/{product_id}/run-copy-agent
POST /products/{product_id}/run-seo-agent

GET /theme
POST /theme/analyze
POST /theme/create-staging-copy
POST /theme/apply-to-staging
POST /theme/rollback-batch

GET /ab-tests
POST /ab-tests/propose
POST /ab-tests/{id}/start
POST /ab-tests/{id}/review
POST /ab-tests/{id}/apply-winner

GET /analytics/summary

GET /change-log
POST /change-log/{change_id}/rollback

GET /settings
POST /settings
```

---

# Safety Rules

Implement strict safety controls:

1. No agent may directly modify the live store without approval.
2. All generated changes must be stored as suggestions first.
3. Every applied change must save old_value and new_value.
4. Every applied change must be reversible.
5. Theme changes must only be applied to a staging/duplicated theme.
6. Do not allow deletion of products.
7. Do not allow modification of orders.
8. Do not allow modification of customers.
9. Do not allow price changes unless explicitly enabled.
10. High-risk changes require manual confirmation.
11. A/B test agent can recommend, not apply directly.
12. Theme builder can generate code, but must show diff before applying.
13. Rollback must work by batch_id and by individual change_id.
14. Log every agent run.
15. Show all errors clearly in portal.

---

# Agent Orchestrator

Create an `AgentOrchestrator` service.

It should:

- register all agents
- run one agent manually
- run multiple agents as a workflow
- store agent run logs
- pass outputs from one agent to another
- create batches
- save suggestions
- enforce safety rules

## Workflow Example

```text
Full Growth Audit Workflow:

1. SiteAuditAgent scans website
2. ProductCopyAgent analyzes products
3. SEOAgent analyzes SEO
4. ConversionAgent analyzes conversion opportunities
5. ThemeUXAgent analyzes layout/theme
6. MerchandisingAgent analyzes product placement
7. TrustPolicyAgent checks trust gaps
8. A/B Test Strategy Agent reviews all suggestions
9. System creates prioritized suggestion batches
10. User approves
11. ShopifyApplyAgent applies approved changes
12. AnalyticsAgent measures impact
13. ABResultReviewAgent reviews test results
```

---

# UI Design

Build the portal UI clean, simple, admin-focused.

Style:

- modern SaaS dashboard
- cards
- tables
- badges for priority and risk
- clear approve/reject buttons
- diff viewer for theme/code changes
- before/after view for copy changes
- green/red/yellow status badges
- mobile responsive but desktop-first

Main navigation:

- Dashboard
- Agents
- Suggestions
- Products
- Theme
- A/B Tests
- Analytics
- Change Log
- Scheduler
- Settings

---

# Example Output From Agents

```json
{
  "agent_name": "ConversionAgent",
  "object_type": "homepage",
  "page_url": "https://artforlight.shop/",
  "issue": "The hero section does not clearly explain the emotional value of the jewelry.",
  "current_value": "Buy 2 Get 1 For Free",
  "suggested_value": "Meaningful Jewelry Designed to Bring Beauty, Light & Intention. Grand Opening: Buy 2, Get 1 Free.",
  "reason": "This version combines the offer with brand meaning and giftability.",
  "priority": "high",
  "risk_level": "low",
  "confidence_score": 0.86,
  "expected_impact": "May increase homepage click-through and add-to-cart rate.",
  "status": "pending"
}
```

---

# Example A/B Test Suggestion

```json
{
  "test_name": "Homepage Hero Offer Messaging",
  "hypothesis": "Adding brand meaning and grand opening context to the offer will increase click-through rate to collections.",
  "variant_a": {
    "headline": "Buy 2 Get 1 For Free"
  },
  "variant_b": {
    "headline": "Meaningful Jewelry Designed to Bring Beauty, Light & Intention",
    "subheadline": "Grand Opening Special: Buy 2, Get 1 Free"
  },
  "recommended_variant": "variant_b",
  "success_metric": "homepage_to_collection_click_rate",
  "guardrail_metrics": ["bounce_rate", "add_to_cart_rate", "purchase_conversion_rate"],
  "estimated_impact": "medium-high",
  "risk_level": "low",
  "test_duration_days": 14
}
```

---

# MVP Implementation Order

Build in this order:

## Phase 1

- FastAPI backend
- PostgreSQL schema
- basic React portal
- SiteAuditAgent
- ProductCopyAgent
- Suggestions page
- Approval flow
- Change log

## Phase 2

- Shopify read-only sync
- Shopify approved product update
- rollback for product fields
- SEOAgent
- ConversionAgent

## Phase 3

- ThemeUXAgent
- staging theme handling
- theme diff viewer
- ThemeConversionBuilderAgent

## Phase 4

- A/B Test Strategy Agent
- A/B tests page
- AnalyticsAgent

## Phase 5

- Scheduler
- Celery/Redis
- ABResultReviewAgent
- automatic weekly reports

---

# Very Important Development Requirements

Do not build a toy demo.

Build a clean, extensible project.

Use:

- environment variables
- typed Pydantic models
- service classes
- repository pattern if useful
- clear error handling
- logging
- migration-ready schema
- Docker Compose
- README with setup instructions

All Shopify writes must go through:

```text
ApprovalAgent → ShopifyApplyAgent → ChangeLog → RollbackAgent
```

Never write directly from:

- ProductCopyAgent
- SEOAgent
- ConversionAgent
- ThemeUXAgent
- ABTestStrategyAgent

---

# Short Prompt Version For Claude Code / Cursor

```text
Build a full-stack AI Growth Agent Portal for my Shopify jewelry store Art For Light: https://artforlight.shop/

Use FastAPI, PostgreSQL, React/Next.js, Docker Compose, Shopify Admin GraphQL API, and OpenAI.

The portal should include multiple agents:
1. Site Audit Agent
2. Product Copy Agent
3. SEO Agent
4. Conversion Agent
5. Theme UX Agent
6. Theme Conversion Builder Agent
7. A/B Test Strategy Agent
8. A/B Result Review Agent
9. Analytics Agent
10. Merchandising Agent
11. Image Alt Text Agent
12. Trust & Policy Agent
13. Approval Agent
14. Shopify Apply Agent
15. Rollback Agent

Main workflow:
Scan → Analyze → Suggest → Review → Approve → Apply → Measure → Rollback

Important safety:
No agent may directly change the live Shopify store without approval.
All changes must be saved as suggestions first.
Every applied change must save before/after values in a change_log table.
Rollback must work per change and per batch.
Theme changes must only be applied to a duplicated/staging theme and must show a diff before applying.
Do not allow product deletion, order changes, customer changes, or price changes by default.

Build portal pages:
- Dashboard
- Agents
- Suggestions
- Products
- Theme Review
- A/B Tests
- Analytics
- Change Log
- Scheduler
- Settings

Each agent should have:
- run manually
- schedule
- logs
- output suggestions
- confidence score
- priority
- risk level

Build the backend API, database schema, frontend pages, agent classes, Shopify service, approval flow, rollback flow, and Docker Compose setup.

Start with MVP:
- SiteAuditAgent
- ProductCopyAgent
- SEOAgent
- ConversionAgent
- Suggestions page
- Approval page
- Shopify read-only sync
- Approved product updates
- Rollback for product fields

Then add ThemeUXAgent and A/B testing modules.
```

---

# System Prompt For All Agents

```text
You are an AI agent inside the Art For Light Growth Portal.

Your job is to improve the Shopify store conversion rate, SEO, UX, trust, and revenue.

You must follow these rules:
1. Never directly change the live store.
2. Always create a suggestion first.
3. Always explain the reason.
4. Always estimate risk.
5. Always estimate expected impact.
6. Never invent product materials, guarantees, or claims.
7. Never delete products.
8. Never modify orders or customers.
9. Never change prices unless explicitly allowed.
10. For theme changes, only work on staging/duplicated themes.
11. Every applied change must be reversible.
12. Prefer low-risk, high-impact conversion improvements.
13. Keep the brand voice elegant, meaningful, warm, and trustworthy.
14. Focus on Art For Light’s positioning: jewelry with meaning, light, beauty, intention, and giftability.
15. When uncertain, create a recommendation instead of applying a change.
```

---

# Portal Button Names

- Run Full Growth Audit
- Run Product Copy Agent
- Run SEO Review
- Run Theme UX Review
- Generate A/B Test Ideas
- Review Pending Suggestions
- Approve Selected
- Apply Approved Changes
- Rollback Last Batch
- Create Staging Theme
- Preview Theme Changes
- Apply Winner

---

# Recommended First Build

Start with:

1. Dashboard
2. Agents page
3. Suggestions page
4. SiteAuditAgent
5. ProductCopyAgent
6. ApprovalAgent
7. ChangeLog
8. RollbackAgent

Then add:

9. ShopifyApplyAgent
10. ThemeUXAgent
11. A/B Strategy Agent
12. AnalyticsAgent

Reason:

First, the system should know how to suggest and save improvements.

Only after that should it know how to change Shopify.
