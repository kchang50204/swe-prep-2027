# 2027 New Grad SWE, Cloud & Security Roadmap

**Updated:** Monday, December 28, 2026  
**Education:** B.S. Computer Science — CSUF (Coursework Completed: Dec 2026 | Degree Conferred: May/June 2027)  
**Target Roles (Feb–June 2027):** SOC/IT Security Associate, AWS Cloud Support Associate, Defense IT/Dev, Junior Backend/Cloud SWE, SDET (OC/LA Hybrid & On-Site)  
**Long-Term Goal:** Backend/Cloud Infrastructure SWE in Gaming (Riot Games, Blizzard, Scopely)  

---

## Core Rules (No Burnout, No Vibe Coding)

* **Weekly Split:** 8 study hrs/day, **6 days/week (Mon–Sat)** + **6x/week Gym**. **Sundays = Full Rest Day.**
* **No AI Autocomplete:** Keep Copilot / Cursor Tab disabled while learning.
* **Socratic AI Only:** Never copy-paste fixes. Read the stack trace bottom-to-top, debug for 30 mins first, then ask AI *why* it failed and type every fix yourself.
* **Notes Setup:** Use `.ipynb` (Jupyter) for CS50P lecture experiments, `.py` for real terminal scripts/problem sets, and `NOTES.md` for bug logs (*Symptom → Root Cause → Fix*).
* **Early Pipeline Rule:** Do not wait to be "100% ready." Start applying right after passing Security+ in late January / early February.

---

## Daily Schedule (Mon–Sat: 8:00 AM – 8:30 PM)

| Time | Block | Focus |
| :--- | :--- | :--- |
| **8:00 – 8:30 AM** | Breakfast | Eat, hydrate, no scrolling |
| **8:30 – 10:30 AM** | **Study 1 (2 hrs)** | Security+ (`SY0-701`) lectures & active notes *(peak energy)* |
| **10:30 – 10:45 AM** | Break | Step away from desk |
| **10:45 – 12:45 PM** | **Study 2 (2 hrs)** | Python (CS50P) / Backend / AWS *(manual coding, no AI)* |
| **12:45 – 1:30 PM** | Lunch | Full meal + light reset |
| **1:30 – 3:00 PM** | **Gym (90 mins)** | Lift + commute/shower *(midday brain reset)* |
| **3:00 – 3:30 PM** | Reset | Post-workout meal / protein |
| **3:30 – 5:30 PM** | **Study 3 (2 hrs)** | Active coding: Problem Sets, **LeetCode Clusters**, & Git pushes |
| **5:30 – 6:30 PM** | Dinner | Full meal, no screens |
| **6:30 – 8:30 PM** | **Study 4 (2 hrs)** | Light review: flashcards, practice Qs, `NOTES.md` *(Feb+: apps/outreach)* |
| **8:30 PM+** | Wind Down | Free time, pack gym bag, aim for 7.5–8 hrs sleep |

---

## LeetCode Cluster Method & 5-Step Interview Script

Solve **5–10 Easy** in one cluster until automatic → then **3–5 Medium** in the same cluster → move to next cluster.

**Always use this 5-step script out loud:**
1. Restate the problem and what you need to return.
2. Ask clarifying questions about edge cases (empty input, duplicates, negative numbers, constraints).
3. Write brief pseudocode and state brute-force vs. optimal time/space complexity.
4. Explain your thought process as you code in Python.
5. Trace your code line-by-line on a small example before running.

*Cluster Order:* **Hash Tracking** (`set`/`dict`) → **Two Pointers** → **Sliding Window** → **Stack** → **Binary Search** → **Linked Lists** → **Trees** → **Graphs**

---

## Phase-by-Phase Roadmap (Dec 28, 2026 – June 2027)

### Phase 1: Security+ Sprint, Python & Git
**Dates:** Dec 28, 2026 – Jan 31, 2027 (5 weeks)
* **Primary:** CompTIA Security+ (`SY0-701`) — 1 domain/week + practice exams #1–#3 + PBQ drills
  * **Target Exam Date:** Jan 29–30, 2027
* **Secondary:**
  * Harvard **CS50P** (Lectures 0–9 + small CLI/JSON script with `pytest` tests)
  * **Git & GitHub** daily (`status`, `add`, `commit`, `push`, `branch`)
  * **LeetCode Clusters:** Hash Tracking (217, 349, 242, 387, 1, 169 → 49, 347, 128) + Two Pointers (125, 167, 15, 11)
  * **CS50 SQL** intro (Lectures 0–1: `SELECT`, `JOIN`, `GROUP BY`, schema design)
* **Milestones:** [ ] Pass Security+ (`SY0-701`)  [ ] Finish CS50P  [ ] Complete Hash Tracking cluster

---

### Phase 2: Backend Core & First Application Wave
**Dates:** February 1 – February 28, 2027 (4 weeks)
* **Applications (Start Early Feb):**
  * Update resume with CSUF degree, **Security+**, sales associate experience, and GitHub link.
  * Apply to **15–20 local OC/LA roles/week** (*Past 24 Hours* filter): SOC Analyst (Tier 1), IT Security Associate, Defense (Northrop, Raytheon, Boeing, L3Harris), and **AWS Cloud Support Associate**.
  * Prep **4–5 STAR behavioral stories** (using sales job + debugging logs).
* **Technical Build:**
  * Finish **CS50 SQL** core lectures (schema design, indexing).
  * Build **1 FastAPI + PostgreSQL REST API** with pagination, input validation, clear errors, unit tests (`pytest`), basic auth/access-control checks, and idempotency handling.
* **Interview Prep:**
  * Continue NeetCode clusters (Sliding Window, Stack, Binary Search, Linked Lists, Trees).
  * Watch **Hello Interview** coding & **AI-assisted coding interview** walkthroughs.
* **Milestones:** [ ] FastAPI + Postgres API on GitHub  [ ] First 60–80 targeted apps sent  [ ] ~45–50 LC problems

---

### Phase 3: AWS Cert, Docker & 50/50 Job Hunt Split
**Dates:** March 1 – March 31, 2027 (4 weeks)
* **Schedule Shift:** Flip to **50/50** (~4 hrs study / ~4 hrs OC/LA job applications, networking, CSUF alumni outreach).
* **Cloud & Shipping:**
  * Complete **AWS Cloud Practitioner Essentials** + hands-on IAM, EC2, S3, VPC, RDS labs → **take AWS cert**.
  * Containerize your FastAPI + Postgres app with **Docker**, add **GitHub Actions** CI/CD tests, and deploy on **AWS**.
* **Applications:** Expand into Junior Backend/Cloud SWE and SDET roles alongside Security+/Cloud Support.
* **Interview Prep:** NeetCode Trees & Graphs + Linux CLI & networking drills (DNS → TCP → TLS → HTTP, ports, logs).
* **Milestones:** [ ] Pass AWS cert  [ ] API live on AWS with Docker & CI/CD  [ ] ~80 LC problems

---

### Phase 4: System Design & Scaling
**Dates:** April 1 – April 30, 2027 (4 weeks)
* **System Design:** Work through **`donnemartin/system-design-primer`** (load balancing, caching, async jobs, queues, indexing) + **Hello Interview** system design walkthroughs.
* **Project Upgrade:** Add **Redis** caching/queue + a basic load test (`k6` or `Locust`) and document real latency/throughput metrics + architecture diagram in `README.md`.
* **Interview Prep:** Weekly mock interviews (coding + explaining project bugs/tradeoffs out loud) + keep sending 15–25 targeted local apps/week.
* **Milestones:** [ ] Deployed API load-tested & documented  [ ] 4+ mock interviews completed

---

### Phase 5: Kubernetes Basics & Full Interview Push
**Dates:** May 1 – June 30, 2027
* **Technical:** Add basic local **Kubernetes** manifests (`Deployment`, `Service`, `ConfigMap`, `kubectl logs`) to your project.
* **Interviews:** Live recruiter screens, OAs, technical rounds, and daily 1-problem LC review + behavioral/STAR polish.
* **Milestones:** [ ] Kubernetes basics working locally  [ ] Sign first full-time tech offer

---

## Parked for Later (After First Job / Month 5+)
Do **not** touch these until the core roadmap is shipped and applications are flowing:
* **MLU-Explain (Amazon)** — core ML/stats concepts
* **`ai-engineering-from-scratch` repo** — hands-on AI engineering projects
* **Deep Kubernetes / Terraform** (add only if pivoting heavily toward DevOps/SRE)