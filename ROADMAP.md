# 2027 New Grad SWE & Cloud Prep Roadmap

**Start Date:** Saturday, December 26, 2026  
**Target Roles (March–June 2027):** Junior Backend/Cloud SWE, DevOps/SRE Associate, SDET, SOC/IT Security Associate (OC/LA Hybrid & On-Site)  
**Long-Term Goal:** Backend/Cloud Infrastructure Engineer in Gaming (Riot Games, Blizzard, Scopely)  
**Location:** Orange County / Greater Los Angeles, CA  

---

## Core Rules (No Burnout, No Vibe Coding)

* **Daily Time Budget:** 5–6 focused hours/day, 5–6 days/week (~30–35 hrs/week). Take **1 full rest day every week**.
* **No AI Autocomplete:** Keep Copilot / Cursor Tab disabled while learning.
* **Socratic AI Only:** Never copy-paste fixes. Ask AI *why* an error occurred, read the stack trace bottom-to-top, and type every fix yourself.
* **Document Bugs:** Log real bugs and tradeoffs in `NOTES.md` (Symptom → Root Cause → Fix) for interview prep.
* **Minimum Viable Resume (March 1):** Do not wait to be "100% ready." Start applying as soon as Security+, a working Python/SQL API, and ~40–50 NeetCode problems are done.

---

## Daily Schedule Template (5–6 Hours)

| Block | Time | Focus |
| :--- | :--- | :--- |
| **Block 1 (Peak Energy)** | 2.0 hrs | Hardest active work: Security+ practice exams, coding from scratch, or NeetCode problems |
| **Block 2 (Build & Study)** | 2.0 hrs | Video lectures (CS50P / AWS / System Design), project building, or Git practice |
| **Block 3 (Light Review)** | 1.0–1.5 hrs | Flashcards, updating `NOTES.md`, reading error logs, (starting March: job apps & LinkedIn outreach) |

---

## 6-Month Phase Plan

### Phase 1: Security+ Sprint & Python Foundations
**Dates:** Dec 26, 2026 – Jan 31, 2027 (5 weeks)
* **Primary (60%):** CompTIA Security+ (`SY0-701`)
  * Week 1 (Dec 26 – Jan 3): Domain 1 — General Security Concepts
  * Week 2 (Jan 4 – Jan 10): Domain 2 — Threats, Vulnerabilities, & Mitigations
  * Week 3 (Jan 11 – Jan 17): Domain 3 — Security Architecture
  * Week 4 (Jan 18 – Jan 24): Domain 4 — Security Operations + Domain 5 — Program Management
  * Week 5 (Jan 25 – Jan 31): Full practice exams, review weak areas, **take exam by Jan 29–31**
* **Secondary (40%):**
  * Harvard **CS50P** (Python): Lectures 0–6 (type every example yourself, zero AI)
  * **Git Basics:** `clone`, `status`, `add`, `commit`, `push`, `branch`, `pull`
* **Milestone:** [ ] Pass CompTIA Security+ (`SY0-701`) & complete core CS50P lectures

---

### Phase 2: Coding Fluency & Algorithms
**Dates:** February 1 – February 28, 2027 (4 weeks)
* **Primary (60%):**
  * Finish CS50P (Lectures 7–9 + small final script)
  * **NeetCode 150 (Python):** Arrays & Hashing → Two Pointers → Sliding Window → Stack → Binary Search
  * Goal: **40–50 problems** solved and re-solved (spaced repetition)
* **Secondary (40%):**
  * Build a small **Python (FastAPI) + PostgreSQL REST API** with raw SQL queries and unit tests
  * Update resume with CSUF degree (Coursework Completed Dec 2026), Security+, sales associate experience, and GitHub project
* **Milestone:** [ ] 1 clean API repo on GitHub  [ ] ~45 NeetCode problems  [ ] Resume finalized

---

### Phase 3: Applications Begin + AWS Certification
**Dates:** March 1 – March 31, 2027 (4 weeks)
* **Primary (60%):**
  * **AWS Certification** (Cloud Practitioner or Solutions Architect – Associate) with hands-on console labs: IAM, EC2, S3, VPC, RDS
* **Secondary (40%):**
  * **NeetCode 150:** Linked Lists → Trees → Tries (reach **~80 total**)
  * **Start Job Applications:** 15–20 targeted OC/LA hybrid/on-site applications/week (filter: *Past 24 Hours*). Target defense (Northrop, Raytheon, Boeing, L3Harris), local tech/SaaS, fintech, SDET, and SOC/IT roles.
  * Send 5 short LinkedIn messages/week to CSUF CS alumni.
* **Milestone:** [ ] Pass AWS cert  [ ] ~80 NeetCode problems  [ ] 60–80 targeted applications sent

---

### Phase 4: System Design & Flagship Cloud Project
**Dates:** April 1 – April 30, 2027 (4 weeks)
* **Primary (60%):**
  * Upgrade your backend into a **deployed, containerized flagship project** (Python or Go + PostgreSQL + **Redis** + **Docker Compose**)
  * Deploy to **AWS** (EC2 or ECS + RDS) with a basic **GitHub Actions** CI/CD test workflow
  * Add a simple load test (`k6` or `Locust`) and document real latency/throughput metrics + architecture diagram in `README.md`
* **Secondary (40%):**
  * Read **`donnemartin/system-design-primer`** on GitHub + watch interview walkthroughs (load balancing, caching, sharding, queues, rate limiting)
  * **NeetCode 150:** Heap/Priority Queue → Graphs (reach **~115 total**)
  * Keep sending 15–20 targeted OC/LA applications/week
* **Milestone:** [ ] Flagship cloud project live & documented  [ ] ~115 NeetCode problems

---

### Phase 5: Kubernetes Basics & Mock Interviews
**Dates:** May 1 – May 31, 2027 (4 weeks)
* **Primary (60%):**
  * Add basic **Kubernetes** manifests (`Deployment`, `Service`, `ConfigMap`) using local Minikube/Kind; practice `kubectl logs` and `kubectl describe pod`
  * Run **1–2 mock interviews/week** (coding + explaining your project's bugs/tradeoffs out loud)
* **Secondary (40%):**
  * Finish **NeetCode 150** (Backtracking & core 1D/2D Dynamic Programming basics)
  * Practice whiteboarding 3 classic System Design prompts (URL Shortener, Rate Limiter, Matchmaking Service)
  * Continue daily applications & recruiter follow-ups
* **Milestone:** [ ] Kubernetes basics working locally  [ ] 4+ mock interviews completed

---

### Phase 6: Full Interview Push
**Dates:** June 1 – June 30, 2027 (4 weeks)
* **Primary:** Live interviews, recruiter screens, OAs, and targeted applications
* **Secondary:** 1 daily LeetCode review problem + rehearsing behavioral/debugging stories from `NOTES.md`
* **Milestone:** [ ] Sign first full-time tech offer (stepping stone toward Year 2+ Riot/gaming backend roles)

---

## Quick Reference: LeetCode 4-Step Method
1. **Solve by hand first (5 mins):** Draw a tiny input on paper and write the brute-force approach out loud.
2. **Find the bottleneck:** Repeated lookup → Hash Map/Set. Subarray/window → Sliding Window/Two Pointers. Shortest path → BFS.
3. **Trace line-by-line** before hitting Run.
4. **Spaced repetition:** Re-solve the problem from a blank screen 3 days later.