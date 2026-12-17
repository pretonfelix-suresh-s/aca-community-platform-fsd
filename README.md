# ACA Community Platform — Functional Specification & Product Architecture

**Role:** Product Manager & Author  
**Domain:** Digital Accessibility Ecosystem (WCAG 2.2 AA · Assistive Technology · Community SaaS)

---

## Overview

**ACA** is a community platform designed for accessibility practitioners, QA engineers, designers, developers, and people with disabilities to collaborate through structured discussions, curated tools/certifications, NVDA screen-reader guides, technical articles, and community events.

This repository preserves the production-style **Functional Specification Document (FSD)** authored from UI designs and stakeholder discovery to guide end-to-end engineering, RBAC security, moderation, and WCAG 2.2 AA compliance.

---

## Key Product Scope & Personas

| Persona / Role | Core Capabilities | Governance & Constraints |
| :--- | :--- | :--- |
| **Guest User** | Browse public discussions, resources, tools, events, guides, and articles | Read-only; gated from posting, RSVPs, and bookmarks |
| **Signed-In User** | Create threads, reply, upvote/downvote, bookmark resources, RSVP to events, submit articles | Edit/delete own content; articles require Admin moderation approval |
| **Admin User** | Full moderation, approve/reject articles, feature content, manage events/tools/resources | Quality control & community safety enforcement |

---

## Modules Specified in the FSD

1. **Authentication & Onboarding:** Google Sign-In auto-provisioning, Email/Phone OTP verification, mandatory first-login profile completion, single-account uniqueness.
2. **Community & Discussions:** Thread creation, nested replies, voting, search, and moderation workflows.
3. **Resources & Tools Directory:** Categorized assistive tech resources, certifications, and tool listings.
4. **NVDA Screen Reader Guide:** Dedicated learning & testing reference module.
5. **Articles Publishing Pipeline:** Contributor submission with Admin approval workflow and featured-content placement.
6. **Events & RSVPs:** Community event lifecycle and attendance tracking.
7. **Non-Functional Accessibility Baseline:** WCAG 2.2 AA conformance across keyboard navigation, focus management, ARIA states, color contrast, and semantic HTML.

---

## Repository Contents

- [ACA Functional Specification Document](docs/ACA_Functional_Specification_Document.md) — Complete functional requirements specification across all modules.
