# Proposal for the Design, Development & Deployment of a Bilingual Educational Content System

**Learner Mobile Application + Admin Console**

---

| | |
|---|---|
| **Prepared for** | British Royal Academy (BRA) Training Institute |
| **Prepared by** | Increments Inc. |
| **In response to** | BRA System Development RFP — Educational Content Solution, V1.0 (17/06/2026) |
| **Submission date** | 22 June 2026 |
| **Proposal version** | V1.0 |
| **Submitted to** | br.royal.academy@gmail.com |
| **Contact** | MD. Shafiqul Islam, CEO — ceo@incrementsinc.com |

---

## Cover Letter

Dear British Royal Academy Evaluation Committee,

Increments Inc. is pleased to submit this proposal in response to your Request for Proposal (RFP V1.0) for the design, development, and deployment of a bilingual (Arabic / English) Educational Content System, comprising a Learner Mobile Application and a comprehensive supporting Admin Console.

We have studied the RFP in detail and have already invested significant pre-engagement effort in understanding your existing mobile application, the referenced prototype, and the operational model of an educational institution serving the Gulf region. As a product studio with **14+ years of experience, 300+ products shipped, and a flagship EdTech delivery (Abwaab) serving 2M+ students across the MENA/GCC region** — including Saudi Arabia and Oman — we are confident we can deliver a secure, scalable, and user-centric platform that meets your modern educational and administrative requirements.

This proposal follows the structure prescribed in Section 5 of your RFP and addresses every functional, performance, and security expectation stated therein. We acknowledge that the detailed Requirements for Development (RFD) will be shared with shortlisted vendors following execution of an NDA, and we are fully prepared to sign such an agreement and refine this proposal accordingly during the evaluation and execution phases.

We treat all information in your RFP as strictly confidential, in accordance with Section 7.

Respectfully submitted,

**MD. Shafiqul Islam**
Chief Executive Officer, Increments Inc.
ceo@incrementsinc.com

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Company Profile](#2-company-profile)
3. [Technical Approach & Technologies](#3-technical-approach--technologies)
4. [Project Governance](#4-project-governance)
5. [Implementation Methodology](#5-implementation-methodology)
6. [Project Plan](#6-project-plan)
7. [Team Structure](#7-team-structure)
8. [Vendor Responsibilities](#8-vendor-responsibilities)
9. [Client Responsibilities](#9-client-responsibilities)
10. [Deliverables](#10-deliverables)
11. [UAT & Acceptance Methodology](#11-uat--acceptance-methodology)
12. [Services Pricing & Payment Terms](#12-services-pricing--payment-terms)
13. [Free Support Period & Ongoing Maintenance Costing](#13-free-support-period--ongoing-maintenance-costing)
14. [Compliance & Confidentiality](#14-compliance--confidentiality)
- [Appendix A — RFP Compliance Traceability Matrix](#appendix-a--rfp-compliance-traceability-matrix)
- [Appendix B — System Architecture Overview](#appendix-b--system-architecture-overview)

---

## 1. Executive Summary

British Royal Academy requires a modern replacement for its current learning platform: a **bilingual (Arabic RTL / English LTR) native mobile application** for learners and a **responsive, role-based Admin Console** to manage the full educational and commercial operation — universities, courses, instructors, learners, orders, installment payments, coordinators, and marketing.

Increments Inc. proposes to deliver exactly this, built on three guiding commitments derived directly from your RFP:

- **Compliance** — Every hard requirement in the RFP is treated as a binding acceptance criterion: app package ≤ 45 MB, cold launch ≤ 2 seconds, iOS 13+/Android 8+ with tablet support, dynamic language toggle without losing screen state, token-based API encryption, and gated content for authenticated learners only.
- **Security** — Token-based (JWT) API encryption, OTP via SMS/WhatsApp, biometric sign-in (Face ID / Touch ID on iOS, fingerprint / face unlock on Android), device-association limits, role-based access control, encrypted database storage, soft-delete, and a complete audit trail — security is designed in, not bolted on.
- **Continuity** — Your existing video library on **VdoCipher is retained** as mandated; we plan a phased, parallel-run migration of your App Store / Google Play presence to business accounts (including D-U-N-S registration) with zero disruption to active learners.

Our approach is research-led. Before writing this proposal we completed a full analysis of the RFP, your existing app, the referenced prototype, the target data model (a 74-model enterprise schema), the full API surface (222 endpoints across 16 modules), and the end-to-end system architecture. This means we begin the engagement with a validated technical foundation rather than a blank page — reducing risk and accelerating delivery.

We commit to a minimum system availability of **99.5%**, complete editable documentation, full source-code and access handover, training, and a free warranty period followed by a clearly costed ongoing support and maintenance plan.

---

## 2. Company Profile

> _Source: incrementsinc.com. Figures marked "to confirm" are pending validation against the official company portfolio PDF; replace before final submission._

**Increments Inc.** is a product studio and software development agency headquartered in **Dhaka, Bangladesh**, with regional offices in **Dubai, UAE** and **Selangor, Malaysia**, and US (Delaware) contracting jurisdiction. We design, build, and ship full-stack web and mobile products for startups and enterprises worldwide.

| | |
|---|---|
| **Positioning** | "We Build. You Scale." — full-stack web & mobile product studio |
| **Experience** | 14+ years |
| **Products shipped** | 300+ |
| **Primary HQ** | 23 Gareeb-e-Newaz Ave, Sector 13, Uttara, Dhaka 1230, Bangladesh |
| **Regional office (UAE)** | Sheikh Zayed Rd, Al Wasl, Dubai, UAE |
| **Regional office (Malaysia)** | 2-1, 1st Floor, Jalan 7/1G-1, Seksyen 7, Bandar Baru Bangi, Selangor |
| **Memberships** | BASIS Member, ISOC (Internet Society) Member |
| **Domains** | EdTech, FinTech, HealthTech, Sports, E-Commerce, Enterprise, SaaS |

### 2.1 Why Increments Inc. is the Right Partner for BRA

- **Direct EdTech & e-learning pedigree** — see references below.
- **GCC/MENA regional experience** — delivered platforms localized and curriculum-aligned for Saudi Arabia, Oman, Jordan, Egypt, Iraq, and a Dubai operating office — directly relevant to a Gulf-based, Arabic-first institution.
- **Single unified engineering language (TypeScript)** across mobile, backend, and admin — fewer hand-off defects, faster delivery.
- **Full IP ownership and source-code handover** to the client.
- **Enterprise assurances** — SOC 2 Type II–aligned processes, code escrow option, IP indemnification, and SLA-backed support.

### 2.2 Relevant References (Educational & Mobile Systems)

> RFP §4 requires references from educational institutions or e-learning platforms. The following are the most relevant projects from our portfolio.

**Abwaab — EdTech / E-Learning Platform (most relevant)**
MENA's leading EdTech platform for grades 7–12, built end-to-end (web + mobile + DevOps) by an 8-person Increments Inc. team. Curriculum-aligned across **6 countries including Saudi Arabia and Oman**. Reported scale: 2M+ students, 12M+ app downloads, 500K+ subscriptions sold. Stack: Next.js, Django, Flutter, PostgreSQL, Redis, AWS — including live class streaming, interactive whiteboards, and analytics.
_Reference: incrementsinc.com/projects/abwaab_
**Reference contact:** Hamdi Tabbaa, Co-Founder, Abwaab — contact details available on request / under NDA.

**Zyura — AI-Powered Medical Learning Platform (EdTech)**
A medical learning platform ([zyura-e.com](https://zyura-e.com)) for medical, nursing, dental, pharmacy, and allied-health students and professionals, combining AI with expert-developed content. Increments developed its flagship module, **Digital Twin** ([digitaltwin.zyura-e.com](https://digitaltwin.zyura-e.com)) — an **AI-powered clinical simulation engine** that creates a real-time physiological digital twin of a patient for practising emergency medicine, cardiology, and critical-care scenarios, with personalized content based on simulation performance. The live product carries our attribution in its footer: _"Developed by Increments Inc."_ Demonstrates advanced AI/simulation engineering for medical education.

> **Client testimonial — Dr. Yousif Sharaf (Bahrain — Zyura Medical LMS):**
> _"Md Shafiq delivered good work on this development project and I enjoyed working with him. His communication was top-notch, he met all deadlines, and his skills were reasonably strong. I enjoyed working with Md Shafiq and will likely have additional jobs for him in the future."_

**Freeletics — Mobile App (HealthTech)**
AI-powered fitness app; 54M+ users across 175 countries. Increments Inc. delivered Android development, performance optimization, and feature engineering. Demonstrates large-scale, high-performance native mobile delivery.

**SokkerPro 2.0 — Mobile App (Sports Analytics)**
Real-time soccer analytics app, built ground-up with Flutter + Django + WebSocket; 500K+ downloads, 4.7★ on Google Play. Demonstrates real-time, data-heavy mobile delivery.

> _Primary educational reference: **Hamdi Tabbaa, Co-Founder, Abwaab** — full contact details available on request / under NDA. Additional client references available on request._

---

## 3. Technical Approach & Technologies

Our technical approach maps every RFP requirement to a concrete, justified technology decision. The platform is a **pnpm monorepo** with three deployable applications sharing a single type-safe contract layer (`@bra/types`), which guarantees the mobile app, admin console, and API never drift out of sync.

### 3.1 Architecture Overview

Three applications, one shared contract:

- **Learner Mobile App** — native (iOS + Android), the primary learner touchpoint.
- **Admin Console** — responsive web application for staff and coordinators to run the full operation, including **Instructor Management** (instructor profiles, invitation workflow, fees percentage, course assignment) and **instructor dashboards** showing performance metrics, per RFP §2.2. Access is governed by Role-Based Access Control (dashboards per role, View-Own-Records).
- **API Backend** — a single secure API serving both clients, backed by PostgreSQL and Redis.

A full architecture diagram is provided in **Appendix B**.

### 3.2 Full Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Mobile App** | React Native (Expo SDK 52, Bare Workflow), TypeScript, Zustand + React Query, React Navigation 7, NativeWind | One TS team covers all layers; OTA updates; ~25–35 MB Hermes build keeps us **under the 45 MB limit** |
| **Video** | VdoCipher React Native SDK (`vdocipher-rn-bridge`) | **Retains BRA's existing VdoCipher library** as mandated (RFP §2.4) |
| **Biometric Sign-in** | react-native-biometrics, react-native-keychain | Fulfils the biometric sign-in required in RFP §2.1 — **Face ID / Touch ID on iOS and fingerprint / face unlock on Android** (via the native BiometricPrompt API), so every device's available biometric is covered. A convenience layer for fast re-login on frequent course access (paired with device-association limits); secure token storage in iOS Keychain / Android Keystore |
| **Localization** | i18next + react-i18next, `I18nManager` | **Dynamic Arabic (RTL) / English (LTR) toggle** without losing screen state |
| **Push** | Firebase Cloud Messaging (FCM) | Notification pushes |
| **Admin Console** | SvelteKit 2 + Svelte 5, Tailwind CSS 4, TanStack tables, ECharts | Responsive desktop/mobile, bilingual, fast data grids for financial/audit views |
| **API Backend** | NestJS (Node.js 22 LTS), TypeScript strict | Modular, DI-based API framework; single secure API surface; 222 endpoints across 16 modules |
| **ORM / Database** | Prisma 6 + PostgreSQL 17 (74 models, 26 enums, 183 indexes) | Kuwaiti Dinar stored at `Decimal(10,3)` precision for installment accuracy |
| **Auth** | JWT (jose, HS256) — 15m access / 30d refresh; OTP via Unifonic (SMS + WhatsApp) | **Token-based API encryption**; OTP delivery as required |
| **Cache / Queue** | Redis 7 | Sessions, rate limiting, OTP store, job queues |
| **Cloud** | AWS `me-south-1` (Bahrain) | Lowest latency to Kuwait (~15–25 ms); Multi-AZ RDS underpins the **99.5% uptime SLA** |
| **Payments** | UPayments (Local Provider) | Kuwaiti payment gateway supporting KNET, Visa/Mastercard, Apple Pay, Google Pay & Samsung Pay; offers card-saving, recurring/subscription billing, a refund API, white-labeled (embedded) checkout, and a merchant dashboard with detailed reporting |
| **CDN (video)** | VdoCipher (existing) | Continuity per RFP §2.4 |

> **Technology note on choices:** React Native is selected over Flutter specifically to unify the entire stack under TypeScript and enable direct type-sharing via `@bra/types`. Payment gateway (UPayments) and OTP provider (Unifonic vs. Msegat) will be finalized against BRA's existing banking and messaging relationships during discovery.

### 3.3 RFP Compliance — How Each Hard Requirement Is Met

| RFP requirement | Our solution |
|---|---|
| App package ≤ 45 MB on initial download | React Native + Hermes engine → ~25–35 MB; asset streaming, no bundled media |
| Cold launch ≤ 2 seconds; animated loader on async work | Hermes precompiled bytecode, lazy routes, mandatory animated loading indicator on every async transaction |
| iOS 13+ / Android 8+; phone + tablet | React Native min-target config; responsive layouts tested across phone & tablet aspect ratios |
| Dynamic AR↔EN toggle without resetting screen state | i18next runtime locale + `I18nManager` RTL flip with state preserved in memory |
| Token-based API encryption | JWT (HS256) access/refresh tokens over TLS; signed, short-lived access tokens |
| Content gated to authenticated, active learners only | Auth middleware on every content route; VdoCipher OTP-based playback tokens |
| OTP via SMS/WhatsApp; Face ID; device-association limits | Unifonic SMS+WhatsApp OTP; biometric sign-in; device registry with configurable per-country limits |
| Installments, promo codes, coordinator referral earnings | Dedicated `Order` / `InstallmentPayment` / `Coupon` / `Coordinator` models with running-balance financial grid |
| RBAC, soft-delete, full audit trail (admin) | Role-permission matrix; soft-delete on all records; immutable audit log capturing user, type, date/time, action, and before/after change |
| App Store/Play business-account migration + D-U-N-S | Phased migration plan (§6, §8) including D-U-N-S registration |
| Minimum 99.5% system availability | AWS Multi-AZ RDS, health checks, monitoring & alerting; defined SLA (§13) |

### 3.4 Security Architecture

- **Authentication:** JWT short-lived access + rotating refresh tokens; OTP (SMS/WhatsApp) for sign-up & password reset; biometric sign-in; device-association limits per country policy.
- **Authorization:** Role-Based Access Control with granular permissions (Add / Edit / View / Delete / View-Own-Records), dashboards per role.
- **Data protection:** Encrypted database storage, TLS in transit, soft-delete for recoverable records, session-timeout handling.
- **Auditability:** Complete audit trail — every create/update/delete/sign-in/sign-out is recorded with user, user type, timestamp, action type, and the from/to change.
- **Content protection:** VdoCipher DRM streaming; catalog, media, and flows fully gated behind authentication.

### 3.5 Core Functional Modules

Derived from our 16-module API map (222 endpoints) and the 74-model data schema:

- **Auth & Security**, **Admin Dashboard & KPIs**, **System Settings**
- **RBAC & Admin Users**, **Country Management**
- **Universities / Colleges / Majors / Semesters**, **Instructors**
- **Courses & Materials** (VdoCipher upload, metadata, preview, analytics, file replacement)
- **Packages** (bundled courses, flexible pricing)
- **Learner Management** (profiles, approval workflow, device info, financial grid)
- **Orders, Payments & Installments**, **Cart & Checkout (mobile)**
- **Coordinators** (referral incentives, earnings, conversion tracking)
- **Marketing** (coupons, learner targeting), **Push Notifications**
- **Instructor Management** (instructor profiles, invitation workflow, fees %, course assignment, instructor performance dashboards — per RFP §2.2)
- **Reports**, **Learner Mobile App**

---

## 4. Project Governance

### 4.1 Communication & Reporting
- **Single point of contact (SPOC)** on each side (Increments Inc. Project Manager ↔ BRA Project Owner).
- **Weekly status report** (progress, completed items, next sprint, risks, decisions needed) and a **weekly sync call**.
- Shared project board for real-time visibility; direct Slack/Teams channel for day-to-day coordination.

### 4.2 Change Management
Because the detailed RFD is shared only post-NDA, a disciplined change process is essential:
- Baseline scope = this proposal + the RFD (once received).
- Any new requirement is logged, impact-assessed (scope/time/cost), and approved in writing before work begins.
- Minor clarifications are absorbed; material scope changes follow a formal Change Request with a quote.

### 4.3 Risk Register (initial)

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | VdoCipher account access / API keys delayed | Med | High | Request credentials at kickoff; mock playback layer until live |
| R2 | App Store / Play business-account migration & D-U-N-S delay | Med | High | Start D-U-N-S registration in week 1; parallel-run old app |
| R3 | RFD introduces scope beyond this proposal | Med | Med | Change-management process; explicit baseline |
| R4 | Payment gateway / bank onboarding (KNET) lead time | Med | Med | Initiate merchant onboarding early; sandbox-first |
| R5 | Content/branding assets not ready for UAT | Low | Med | Asset checklist issued at kickoff |
| R6 | Bilingual (RTL) edge-case defects | Med | Low | RTL test matrix; native Arabic QA pass |

---

## 5. Implementation Methodology

We deliver using **Agile / Scrum** with fixed-length sprints (recommended 2 weeks), each ending in a demonstrable increment.

- **Ceremonies:** sprint planning, daily async stand-up, sprint review/demo, retrospective.
- **Definition of Done:** code reviewed, automated tests passing, deployed to staging, documented.
- **Engineering practices:** trunk-based development with PR review, CI/CD pipelines (GitHub Actions + Expo EAS), automated testing, and environment promotion (Dev → Staging → Production).
- **Implementation order** follows the dependency-sequenced sprint plan derived from our API task list: foundation & auth first, then academic structure, courses/materials, commerce (orders/installments), coordinators/marketing, reports, and the mobile learner experience, with hardening and migration last.

---

## 6. Project Plan

> _The project runs across **8 two-week sprints (23 Jun → 12 Oct 2026)**, targeting mid-October delivery — with dedicated sprints for UAT and for transition/go-live. The phases below map onto that sprint schedule — see the sprint-by-sprint breakdown and payment plan in §12.2._

| Phase | Key activities | Output |
|---|---|---|
| **1. Discovery & NDA** | NDA signing, RFD review, access provisioning, final tech confirmations, D-U-N-S registration started | Confirmed scope baseline, project charter |
| **2. UI/UX Design** | Vendor-owned custom UI/UX (bilingual, minimalist white/gray per RFP), design system, prototype review | Approved designs |
| **3. Backend & Admin Build** | API (16 modules), database, RBAC, audit trail, admin console | Working admin console + API on staging |
| **4. Mobile App Build** | Learner app, auth/OTP/biometric, catalog, cart, checkout/installments, VdoCipher playback, bilingual toggle | Working mobile app on staging |
| **5. Integration & Hardening** | Payments, push, performance tuning (≤2s / ≤45MB), security pass | Release-candidate build |
| **6. UAT** | Client acceptance testing, defect resolution, sign-off | Signed UAT acceptance |
| **7. Transition & Deployment** | Business-account migration, App Store profile refresh, phased parallel rollout, production go-live | Live in production |
| **8. Warranty & Handover** | Documentation, training, source-code & access handover, warranty support begins | Project closure |

A detailed milestone schedule with calendar dates and a Gantt chart will be provided upon engagement confirmation.

---

## 7. Team Structure

A dedicated cross-functional team, scaled to the engagement:

| Role | Responsibility |
|---|---|
| **Project Manager / SPOC** | Planning, reporting, client communication, risk & change management |
| **UI/UX Designer** | Custom bilingual design system & screens (RFP requires vendor-owned UI/UX) |
| **Mobile Engineer(s)** — React Native | Learner app, VdoCipher, biometric, RTL/LTR |
| **Backend Engineer(s)** — NestJS/Prisma | API (16 modules), auth/security, payments, audit trail |
| **Frontend Engineer(s)** — SvelteKit | Admin console |
| **QA Engineer** | Test plans, automation, performance & security testing, RTL/Arabic QA |
| **DevOps Engineer** | CI/CD, AWS infrastructure, monitoring, deployment |

> _Named team members, CVs, and exact headcount available on request and confirmed at contracting._ Org chart and escalation path: Engineers → PM → CEO (MD. Shafiqul Islam) for executive escalation.

---

## 8. Vendor Responsibilities

Increments Inc. will:
- Design **custom, vendor-owned UI/UX** (the referenced prototype is not approved; we provide our own designs per RFP note).
- Build, test, and deliver the **Learner Mobile App** (iOS + Android) and the **responsive Admin Console**.
- Implement all functional modules, security, RBAC, audit trail, payments, installments, coupons, and coordinator referral logic.
- Integrate and retain **VdoCipher**; integrate the agreed payment gateway and OTP provider.
- Meet all stated performance, size, compatibility, and security requirements.
- Execute the **transition & deployment** plan: business-account migration, **D-U-N-S registration**, App Store profile refresh, phased parallel rollout with backward compatibility.
- Provide complete editable documentation, training, source code, and all access credentials.
- Provide a free warranty period and ongoing support per the SLA.

---

## 9. Client (BRA) Responsibilities

To ensure on-time delivery, BRA will provide:
- A designated **Project Owner / SPOC** and timely decisions and approvals.
- **VdoCipher account access** and API credentials (RFP §2.4).
- Cooperation and authority for **App Store / Google Play business-account migration** and D-U-N-S registration (RFP §2.3).
- **Payment-gateway / bank merchant** onboarding information and approvals (UPayments / KNET).
- The **detailed RFD** post-NDA, plus business rules and operational requirements.
- **Content and branding assets** (course media, logos, copy, screenshots) for UAT and store profiles.
- Timely **UAT feedback and sign-off** within agreed windows.

---

## 10. Deliverables

| # | Deliverable |
|---|---|
| 1 | Final **Learner Mobile Application** — iOS + Android, store-ready |
| 2 | **Admin Console** — responsive, bilingual, role-based |
| 3 | **Full source code** + repository access |
| 4 | **All access requirements** — infrastructure, accounts, credentials |
| 5 | **System architecture** documentation (editable) |
| 6 | **Technical specification** (editable) |
| 7 | **Database design** documentation (74-model schema) |
| 8 | **API documentation** (222 endpoints, 16 modules) |
| 9 | **Deployment guides** |
| 10 | **Administrator manual & user guides** |
| 11 | **Security procedures** documentation |
| 12 | Training for administrators / staff |

All documentation will be delivered in **editable electronic format** and updated to reflect the final production environment prior to project closure (RFP §3.1).

---

## 11. UAT & Acceptance Methodology

- **Test strategy:** functional testing per module, **performance testing** (cold launch ≤ 2s, package ≤ 45 MB), security testing, **bilingual/RTL testing**, and a **device-compatibility matrix** (iOS 13+, Android 8+, phone + tablet).
- **UAT cycle:** Increments Inc. delivers a release candidate to staging → BRA executes UAT against agreed acceptance criteria → defects logged and triaged by severity (Critical / High / Medium / Low) → fixes delivered → re-test.
- **Acceptance criteria:** all Critical and High defects resolved; performance and security targets met; agreed feature checklist complete.
- **Sign-off:** formal written UAT acceptance by BRA gates production deployment.

---

## 12. Services Pricing & Payment Terms

**Pricing model — Professional (Fixed), Managed Team.** This engagement is offered on our **Professional** tier in fixed mode — a dedicated managed team of **160 hours/month at USD 7,200/month**, inclusive of a dedicated Project Manager, internal QA, and DevOps/CI-CD setup. Work is delivered in **2-week sprints**. To deliver this scope to the standard BRA expects — without compressing UAT and deployment into a single rushed sprint — we propose an **8-sprint plan completing by mid-October 2026**, with separate, dedicated sprints for UAT and for transition/go-live.

### 12.1 Headline Commercials

| Item | Amount (USD) |
|---|---|
| Monthly rate (Professional Fixed — 160 hrs/mo) | **$7,200 / month** |
| Per-sprint fee (2 weeks = ½ month) | **$3,600 / sprint**, payable **in advance** at the start of each sprint |
| Project duration | **8 sprints (16 weeks)** — 23 Jun 2026 → 12 Oct 2026 |
| **Total project fee** | **$28,800** (8 × $3,600) |
| Payment currency & method | USD — direct bank transfer (per agreed invoicing) |
| Taxes / VAT | Exclusive of any applicable taxes/VAT, charged at actuals if required |

### 12.2 Sprint-wise Advance Payment Schedule

Each sprint begins with an **advance payment** ($3,600) before that sprint's work commences. The first payment also serves as the project kickoff / mobilization payment.

| Sprint | Dates (2026) | Milestone focus | Payment (advance) |
|---|---|---|---|
| **Sprint 1** | 23 Jun → 06 Jul | Kickoff, NDA, discovery, architecture, project setup, D-U-N-S started | $3,600 |
| **Sprint 2** | 07 Jul → 20 Jul | UI/UX design system, core backend foundation & auth | $3,600 |
| **Sprint 3** | 21 Jul → 03 Aug | Admin console + API: academic structure, courses & materials | $3,600 |
| **Sprint 4** | 04 Aug → 17 Aug | Commerce: orders, installments (UPayments), coordinators, marketing | $3,600 |
| **Sprint 5** | 18 Aug → 31 Aug | Mobile app: auth/OTP/biometric, catalog, cart, checkout, VdoCipher | $3,600 |
| **Sprint 6** | 01 Sep → 14 Sep | Integration & hardening (≤2s / ≤45MB), security pass, push, reports | $3,600 |
| **Sprint 7** | 15 Sep → 28 Sep | UAT, defect resolution & acceptance sign-off | $3,600 |
| **Sprint 8** | 29 Sep → 12 Oct | Transition & deployment, business-account migration, go-live & handover | $3,600 |
| | | **Total** | **$28,800** |

> _Note: This 8-sprint timeline targets mid-October 2026 delivery. We have deliberately allocated separate sprints for UAT (Sprint 7) and for transition/go-live (Sprint 8) rather than compressing both into one — this protects quality and reduces deployment risk. Sprint scope is indicative and will be confirmed against the detailed RFD during Sprint 1; should the RFD materially expand scope, additional sprints are billed at the same $3,600/sprint rate via the change-management process (§4.2)._

---

## 13. Free Support Period & Ongoing Maintenance Costing

### 13.1 Free Warranty Period — 3 Months
Following go-live, Increments Inc. provides a **free warranty period of 3 months** (at no cost), covering, per RFP §3.2:
- Incident management & **bug fixes**
- **Security updates**
- **Performance monitoring & preventive maintenance**
- **Technical assistance**

### 13.2 Service Level Agreement (SLA)
- **Minimum system availability: 99.5%** (underpinned by AWS Multi-AZ infrastructure and monitoring).
- **24/7 maintenance & monitoring coverage** — round-the-clock; the response & resolution targets below apply on a 24/7 basis.
- **Response & resolution targets:**

| Severity | First response | Target resolution |
|---|---|---|
| Critical (system down) | Immediate | 30 minutes |
| High | 1 hour | 4 hours |
| Medium | 1 hour | 8 hours |
| Low | 1 hour | Next security patch / release |

- **Escalation:** Support engineer → PM → CEO.
- **Channels:** dedicated email / WhatsApp; **periodic service reporting** (monthly).

### 13.3 Long-Term Support & Maintenance — 12 Months
After the free warranty period, Increments Inc. offers a **long-term support & maintenance contract for 12 months at USD 1,000 / month**, covering:
- **Regular maintenance** and related adjustments
- **Version updates** to the next LTS (framework / runtime / dependency upgrades)
- **System protection & monitoring** on a regular basis
- **24/7 maintenance & monitoring coverage**
- Continued SLA coverage per §13.2

| Item | Detail |
|---|---|
| Free warranty | 3 months (included, no cost) |
| Long-term support term | 12 months |
| Long-term support fee | **USD 1,000 / month** |
| Coverage | 24/7 maintenance & monitoring |
| Scope | Regular maintenance, next-LTS version updates, security protection & monitoring, related adjustments |

---

## 14. Compliance & Confidentiality

- **Compliance:** This proposal is structured per RFP §5 and addresses RFP §4 vendor expectations — proven mobile & LMS experience, educational references, a detailed project plan, compliance with app-size/performance/security requirements, documentation/training/support, and a clear transition & deployment strategy. A full traceability matrix is provided in **Appendix A**.
- **Confidentiality (RFP §7):** Increments Inc. treats all information in the RFP and forthcoming RFD as strictly confidential, to be used solely for preparing and executing this engagement, and will sign BRA's NDA prior to receiving the detailed requirements.

---

## Appendix A — RFP Compliance Traceability Matrix

| RFP section | Requirement | Addressed in |
|---|---|---|
| §2.1 | Bilingual mobile app, performance, security, core features | §3.2, §3.3, §3.5 |
| §2.2 | Admin console, RBAC, audit trail, functional modules | §3.4, §3.5 |
| §2.3 | Transition & deployment, business migration, D-U-N-S | §6, §8 |
| §2.4 | CDN — retain VdoCipher | §3.2 |
| §3.1 | Documentation (editable) | §10 |
| §3.2 | SLA & ongoing support, 99.5% uptime | §13 |
| §4 | Vendor expectations & references | §2, §5, §6 |
| §5 | Proposal structure | Entire document |
| §7 | Confidentiality | §0, §14 |

---

## Appendix B — System Architecture Overview

```
                          ┌──────────────────────────┐
                          │      Learner Mobile       │
                          │  React Native (iOS/Android)│
                          │  AR (RTL) / EN (LTR)       │
                          └────────────┬──────────────┘
                                       │ HTTPS / JWT
        ┌──────────────────┐           │           ┌──────────────────┐
        │   Admin Console   │───────────┤           │   VdoCipher CDN   │
        │   SvelteKit (web) │  HTTPS/JWT │           │  (existing video) │
        │  + Instructor Mgmt│           │           └─────────┬────────┘
        └──────────────────┘           │                     │
                                        ▼                     │
                          ┌──────────────────────────┐        │
                          │   API Backend (NestJS)    │◄───────┘ playback tokens
                          │   16 modules / 222 routes  │
                          └─────┬──────────────┬──────┘
                                │              │
                    ┌───────────▼───┐   ┌──────▼────────┐
                    │ PostgreSQL 17 │   │   Redis 7      │
                    │ (RDS Multi-AZ)│   │ cache/OTP/queue│
                    └───────────────┘   └───────────────┘
        External: UPayments (KNET/Visa) · Unifonic (SMS/WhatsApp OTP) · FCM (push)
        Hosting: AWS me-south-1 (Bahrain) — 99.5% uptime
```

---

_Prepared by Increments Inc. — ceo@incrementsinc.com — in response to BRA RFP V1.0._
