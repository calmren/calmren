# Kia ora, I’m Cal

I connect the tools organisations already run using clean endpoints, MCPs, and practical software, giving small teams real leverage without a six-month integration project or another bloated dashboard. AI only goes where it removes genuine daily friction, rather than bolting generic AI onto everything and wondering three months later why nobody touches it. Everything underneath stays model-agnostic so the setup moves with the times instead of locking into one vendor.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/connected-systems-dark.svg">
  <img src="assets/connected-systems-light.svg" width="760" alt="Existing tools (email and inbox, payments and billing, accounts and banking, events and website) stay put on the left and connect via MCPs and clean endpoints into an operational layer of tidy records, rules, and permissions. AI sits only at real friction points such as Kyne Compose, backed by a swappable model-agnostic slot, while a person steps out of manual glue to review and decide on the right.">
</picture>

## Live systems built this way

**[Kyne](https://calmren.com/kyne)** connects contacts with the payment systems, accounting, event ticketing, email, and website forms an organisation already runs. It includes **Kyne Compose**: one person drafts, clear rules handle the layout, another checks it, and nobody loses an afternoon fighting a rich-text editor. In production in New Zealand.

**[Newsren](https://calmren.com/newsren)** reads across news sources, maps the people, themes, and developments that connect, and turns them into a focused briefing rather than another noisy feed. Live in production.

## Keeping production solid as models move

Generating code is the easy part now; keeping real organisations safe in daily production is the work. Changes ship through a lean, model-agnostic verification harness across rival AI models so no model marks its own homework, backed by exact-commit reviews and risk-triggered checks. Rule one is that every line in the harness has to earn its place: test across as many models as you can afford, and set time aside continuously to prune and adjust as models change so yesterday’s scaffolding never gets in the way.

<details>
<summary><strong>Example: Publishing without rich-text editor misery (Kyne Compose)</strong></summary>
<br>
Instead of dragging columns, fixing spacing bugs, and juggling recipient lists across separate tabs, staff write plain content once. Deterministic templates and consent rules shape the send, a second person reviews and approves, and delivery events flow straight back to the relationship history.
</details>

<details>
<summary><strong>Example: Payments, accounts, and records without CSV glue</strong></summary>
<br>
Recurring payments, accounting and bank activity, event tickets, and website enquiries connect directly into one privacy-isolated timeline. Routine matches reconcile automatically so people only spend time on genuine edge cases.
</details>

---

Production repositories stay private because real organisations run on them, though I share sanitised harness patterns and occasional working notes as things prove out. Currently at capacity for client builds; more context lives at [calmren.com](https://calmren.com).

<sub>Carleen Chamberlain · Calmren · Aotearoa New Zealand</sub>
