# Prop Expert MVP Roadmap

This roadmap converts the business-first strategy into an execution sequence for a lean SaaS launch.

## Product Positioning

- **99acres sells inventory.**
- **Prop Expert sells confidence.**

Everything below prioritizes trust-building workflows over broad listing volume.

## Locked Stack

- **Editor:** VS Code
- **Frontend deployment:** Vercel
- **Backend hosting:** DigitalOcean
- **Database:** Managed PostgreSQL
- **Payments:** Razorpay

Avoid adding optional tools until revenue and user feedback justify them.

## Build Sequence (Week-by-Week)

## Week 1 — Non-Negotiable Foundation

1. Auth + role system
   - Roles: `Consultant`, `Investor`, `Admin`
2. Consultant subscription
   - Razorpay flow for **₹599** plan
   - Gate core consultant features behind active subscription
3. Property database
   - Admin-only manual property entry

**Goal:** Establish secure access, monetization, and initial data inventory.

## Week 2 — Core Moat

1. Comparison engine
   - Build repeatable, transparent property comparison logic
2. Consultant dashboard
   - Save shortlisted properties
   - Compare selected properties
   - Share comparison output with investors

**Goal:** Deliver the core value consultants are paying for.

## Week 3 — Investor Experience + Operations

1. Investor flow
   - Inputs: budget, investment goal, and constraints
   - Output: guided comparison shortlist
2. Consultant connect
   - Investor can connect with a consultant for assisted decisions
3. Admin approval system
   - Approval workflow for sensitive updates and operational controls

**Goal:** Complete end-to-end marketplace confidence loop.

## Release Principle

After Week 3, the product is monetizable and can actively sell the **₹599 consultant plan**.

## Delivery Guardrails

- Do not build every feature in parallel.
- Prioritize shipping weekly slices that can be tested with real users.
- Keep architecture simple; avoid overengineering before product-market validation.
