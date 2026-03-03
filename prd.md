---
name: prd
description: Creates a comprehensive Product Requirements Document (PRD). Use when the user asks to write a PRD, product spec, or requirements document for a feature or product.
---

# Product Requirements Writing Skill

When asked to write a PRD:

1. **Gather context first** — Ask for any missing information before writing:
   - What is the product/feature?
   - Who are the target users?
   - What problem does it solve?
   - What are the business goals?
   - Any technical constraints or existing systems involved?

2. **Write the PRD** using this structure:

---

## Executive Summary
- Problem something
- Proposed solution
- Expected business impact
- High-level timeline and resources

## Product Overview
- Product vision (1–2 sentences)
- Target users and personas
- Value proposition
- Success metrics (KPIs)

## Functional Requirements
For each feature, provide:
- Description
- User stories: *"As a [user], I want [action] so that [benefit]."*
- Acceptance criteria: Given / When / Then format
- Priority (P0 / P1 / P2)

## Non-Functional Requirements
- Performance targets (latency, throughput)
- Security and compliance requirements
- Accessibility (WCAG 2.1 AA)
- Reliability / uptime targets

## Technical Considerations
- High-level architecture
- Key integrations and APIs
- Data model overview
- Infrastructure needs

## Out of Scope
- Explicitly list what is NOT included in this release

## Open Questions
- List any unresolved decisions or dependencies

## Appendix
- Relevant research, links, or references

---

3. **Output format**: Write in clean markdown, suitable for pasting into Notion, Confluence, or a GitHub repo. Use tables where helpful for prioritization or comparisons.
