<!--
FILL: search this file for "FILL" and check or replace each marked line. Comments like this do not show on GitHub.
-->

<div align="center">

<h1>Sarvesh Joshi</h1>

<h3>Backend &amp; Applied-AI Engineer</h3>

<p>Pune, India &nbsp;|&nbsp; B.Tech IT, PICT Pune (2024–2028) &nbsp;|&nbsp; FinTech &amp; banking security</p>

<a href="mailto:sarveshjoshipict@gmail.com"><img src="https://img.shields.io/badge/Email-2563eb?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://github.com/sarveshjoshi245"><img src="https://img.shields.io/badge/GitHub-2563eb?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
<a href="https://www.linkedin.com/in/sarvesh-joshi-9b662a311"><img src="https://img.shields.io/badge/LinkedIn-2563eb?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>

</div>

---

## About

I build backend systems that stay correct under real constraints: audit trails, rule engines and fraud defences.
I am looking for a **backend or applied-AI internship at an early-stage startup**, where I can own features end to end and ship weekly.
Strongest in **Java and Spring Boot**, data-heavy backends, and security-minded design for fintech.

---

## Highlights

<div align="center">

<img src="https://img.shields.io/badge/Identity%20Resolution%20F1-0.976-2563eb?style=flat-square&labelColor=334155" alt="F1 0.976"/>
<img src="https://img.shields.io/badge/False%20Merges-0-2563eb?style=flat-square&labelColor=334155" alt="Zero false merges"/>
<img src="https://img.shields.io/badge/Verification%20Checks-58%2F58-2563eb?style=flat-square&labelColor=334155" alt="58 of 58 checks"/>
<br/>
<img src="https://img.shields.io/badge/InC%202026%20%C2%B7%20MultiShield-Winner-2563eb?style=flat-square&labelColor=334155" alt="InC 2026 winner, MultiShield"/>
<img src="https://img.shields.io/badge/ROBOLIGA%2025-Winner-2563eb?style=flat-square&labelColor=334155" alt="ROBOLIGA 25 winner"/>
<img src="https://img.shields.io/badge/Monad%20Blitz%20Pune%20V3-Winner-2563eb?style=flat-square&labelColor=334155" alt="Monad Blitz Pune V3 winner"/>
<img src="https://img.shields.io/badge/Globathon-Finalist-2563eb?style=flat-square&labelColor=334155" alt="Globathon finalist"/>

</div>

<sub>The first three figures are documented in the Sugam Setu repository (500-unit test corpus).</sub>

---

## Projects

### 1. Sugam Setu
**One shared identity for Maharashtra's industrial approvals** · Smart India Hackathon 2026 · [Repository](https://github.com/sarveshjoshi245/sugam-setu--3-) · [Live demo](https://sugam-setu-3.onrender.com)

| | |
|:--|:--|
| **Problem** | Departments keep conflicting records for the same industrial unit, so approvals stall and nobody is accountable. |
| **Solution** | Resolves fragmented records into one "golden record" per unit, flags contradictions against statutory thresholds, runs SLA clocks and escalations, and keeps an append-only, hash-chained audit trail. |
| **Result** | 0.976 F1, zero false merges, 58/58 checks. |
| **Stack** | Python, FastAPI, SQLAlchemy, SQLite (PostgreSQL via one config change), scikit-learn, OR-Tools CP-SAT scheduler, dependency-free JavaScript front end |
| **My role** | Scoped the problem against the existing MAITRI 2.0 portal and built the prototype. <!-- FILL: confirm, and add which engines or modules you wrote --> |


### 2. Gatekeeper
**Multi-tenant API management platform** · Personal project · <!-- FILL: [Repository](URL) -->

| | |
|:--|:--|
| **Solution** | REST APIs to manage tenants and API route configurations, with JWT authentication and role-based access control. Configuration version history and audit logging track every change, and Kafka publishes configuration update events. |
| **Stack** | Java, Spring Boot, Spring Security, JWT, JDBC, Kafka |
| **My role** | Developed the APIs, authentication, version history, audit logging and Kafka integration. |

### 3. MultiShield
**Zero Trust security for digital banking** · Winner, InC 2026 · [Repository](https://github.com/smit-27/multi_shield_og)

| | |
|:--|:--|
| **Solution** | Continuous verification instead of trusting a user after login. Behavioural and transaction-risk signals feed a policy engine that decides to allow, challenge, escalate or deny, with blockchain-backed audit records. |
| **Result** | Winner of InC 2026 (Impetus and Concepts, PICT) in the Computer Networks and Security Systems domain. |
| **Stack** | React and Vite, Node.js and Express, Python FastAPI with scikit-learn (Random Forest), Keycloak, Solidity and Ethers.js on Ethereum Sepolia, Docker |
| **My role** | Backend and security engineering: REST APIs, JWT-based authentication and audit logging, the same areas I built in Gatekeeper. <!-- FILL: draft based on your resume. Edit it to what you actually built --> |

### 4. CommitPool
**On-chain commitment pools** · Winner, Monad Blitz Pune V3 · [Repository](https://github.com/atharva-glitch10/commit-pool)· [Live demo](https://commit-pool-wutn.vercel.app)

| | |
|:--|:--|
| **Solution** | Participants stake funds on a daily goal. A Solidity contract handles escrow and settlement, and signed device attestations verify check-ins, bound to chain, contract, pool, member and day to prevent replay. Deployed on Monad Testnet. |
| **Stack** | Solidity 0.8, Foundry (18 tests including fuzzing), React 19, Vite, TypeScript, wagmi and viem, serverless oracle on Vercel |
| **My role** | Backend and contract logic: settlement and claim flows, and signature-based check-in verification. <!-- FILL: draft based on your resume. Edit it to what you actually built --> |

### 5. Semantic Movie Recommender
**Search movies by plot or theme** · Personal project

| | |
|:--|:--|
| **Solution** | Converts movie descriptions into text embeddings stored in a vector database. Natural-language queries are embedded and ranked by cosine similarity, returning the three closest matches. |
| **Stack** | Text embeddings, vector database, cosine similarity <!-- FILL: add the language, embedding model and vector DB you used --> |

### 6. Assay
**Red-teaming payment-fraud defences** · Mastercard Innovation Challenge 2026 · [Repository](https://github.com/Aditya-Patil27/team_name) · [Live demo](https://adversarial-payments.vercel.app)

| | |
|:--|:--|
| **Problem** | Fraud models are often tested with perturbations a real attacker could never make. |
| **Solution** | Constraint-aware evasion attacks against an XGBoost fraud detector, plus indirect prompt-injection tests against agentic payment workflows, compared on one scorecard of attack success versus defence cost. |
| **Approach** | Reproducible, with provenance and stated limits. The repo reports that attack success does not fall under retraining, and frames attacker cost as the honest headline. |
| **Stack** | Python 3.12, XGBoost, Prefect, TypeScript dashboard on Vercel, Groq and NVIDIA NIM for the agentic tests |
| **My role** | Comms and compliance lead on a team of five: owned the documentation, deck, demo video, written walkthrough and submission. |

---

## Skills

<div align="center">

<img src="https://img.shields.io/badge/Java-334155?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
<img src="https://img.shields.io/badge/Spring%20Boot-334155?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/>
<img src="https://img.shields.io/badge/Python-334155?style=flat-square&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/FastAPI-334155?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
<img src="https://img.shields.io/badge/React-334155?style=flat-square&logo=react&logoColor=white" alt="React"/>
<img src="https://img.shields.io/badge/TypeScript-334155?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
<img src="https://img.shields.io/badge/Solidity-334155?style=flat-square&logo=solidity&logoColor=white" alt="Solidity"/>
<img src="https://img.shields.io/badge/Kafka-334155?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka"/>
<img src="https://img.shields.io/badge/PostgreSQL-334155?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/MySQL-334155?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
<img src="https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/Git-334155?style=flat-square&logo=git&logoColor=white" alt="Git"/>

</div>

**Also:** REST APIs · JWT · Spring Security · JDBC · database transactions · embeddings · semantic search · vector databases · RAG · scikit-learn · XGBoost · C++ and SQL for problem solving

---

## Beyond projects

- **Problem solving:** 300+ problems on LeetCode and Codeforces; 2-star on CodeChef
- **Robotics:** built two competition robots and helped integrate the mechanical and control systems for the team that won ROBOLIGA 25
- **Finance Club:** published fintech analyses in the Sunday Spotlight series
- **Leadership:** PICT Entrepreneurship Development Club; InC Escort Head, leading student escorts and coordinating logistics to keep judging on schedule
- **Education:** B.Tech in Information Technology, PICT Pune, 2024–2028, 8.98 SGPA

---

<div align="center">

**Founder hiring an intern who ships?** &nbsp; <a href="mailto:sarveshjoshipict@gmail.com">sarveshjoshipict@gmail.com</a>

</div>
