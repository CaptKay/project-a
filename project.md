# IT Vendor Benchmark

## Project Summary

This project builds a **live comparison dashboard** that benchmarks IT vendors against one another, helping both our internal team and our customers make better-informed purchasing decisions. 

Think of it like comparing Amsterdam to Rotterdam — two major cities, both viable, but with different cost structures, margins, and results. Our job is to make those differences visible and explainable.

---

## The Problem We're Solving

When a customer wants to buy IT products from a specific vendor, we currently lack a structured way to:

1. **Understand our own history** — if we bought a product for €X last year and it's significantly more expensive now, we need to be able to explain why, or flag it as a bad deal.
2. **Compare vendors fairly** — a single vendor's pricing only makes sense in context. We need side-by-side benchmarks against similar vendors in the same category.
3. **Be transparent with customers** — customers deserve to see the reasoning behind our recommendations, not just the outcome.

---

## Goals

| # | Goal | Description |
|---|------|-------------|
| 1 | Internal insight | Understand historical purchase prices, margins, and trends across vendors |
| 2 | Vendor comparison | Compare a target vendor against 2–3 similar vendors on price, margin, and performance |
| 3 | Customer transparency | Present findings in a clear, live dashboard customers can understand |
| 4 | Deal quality signals | Flag when a current price is anomalous vs. historical baseline |

---

## Scope (Pressure Cooker / MVP)

This is a **time-boxed prototype**. We are working with **mock-up data only** — no live integrations, no real customer data, no vendor API connections in this phase.

The goal is to validate the concept and dashboard design before investing in real data pipelines.

**In scope:**
- Mock vendor and product dataset (generated or manually created)
- Margin and price comparison logic
- Live comparison dashboard (web-based)
- At least one sample benchmark scenario (e.g. Vendor A vs. Vendor B for a given product category)

**Out of scope (for now):**
- Real purchasing data or ERP integration
- Customer-facing login / access control
- Automated vendor pricelist ingestion

---

## Data

All data in this phase is **mock/synthetic**. The schema should reflect real-world structure so we can swap in real data later.

Suggested mock data fields:

```
vendor_name       # e.g. "VendorA", "VendorB"
product_category  # e.g. "Laptops", "Networking", "Storage"
product_name      # specific product
purchase_price    # what we paid
list_price        # vendor's listed price
margin_pct        # (list - purchase) / list
purchase_date     # for historical trend
customer_id       # anonymised, for context
```

---

## Dashboard (Primary Output)

A **live comparison view** showing:

- Side-by-side vendor cards for a selected product category
- Margin % and price delta vs. historical average
- A visual signal (green / amber / red) for deal quality
- Trend line: how prices have moved over time for the same product

The dashboard should be self-explanatory enough that a customer can look at it and understand why we recommend one vendor over another.

---

## For Claude (AI Context)

When working on this project:

- **Primary language:** Python
- **Data:** Mock only. Generate or load from a local CSV/JSON fixture — do not connect to external sources.
- **Output target:** A dashboard (e.g. using Streamlit, Dash, or a React frontend with a simple backend)
- **Tone of logic:** Favour clarity over cleverness. This needs to be explainable to non-technical stakeholders.
- **Key metric:** Margin percentage is the north star. Price alone is less important than what margin it implies.
- **Comparisons:** Always compare a vendor against at least one peer in the same product category, never in isolation.
- When generating mock data, make it realistic (plausible price ranges, vendor names, product categories).
- Flag any assumptions made about data structure or business logic clearly in comments.

---

## Team

| Role | Responsibility |
|------|---------------|
| Project lead | Scope, customer communication, sign-off |
| Developer | Dashboard build, data model, mock data |
| (Future) Data analyst | Real data integration, margin modelling |

---

## Status

**Phase:** Pressure cooker / prototype  
**Data:** Mock  
**Next step:** Agree on dashboard tech stack and generate initial mock dataset
