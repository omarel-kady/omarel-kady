<p align="center">
  <img src="assets/profile-banner.svg" alt="Omar Hassan, full-stack developer in Cairo. A drawn system map connects interface, API and data." width="100%" />
</p>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3000&pause=2200&color=C49A5C&center=true&vCenter=true&width=700&height=38&lines=The%20interface%2C%20the%20API%2C%20the%20schema%20underneath%20it%2C%20and%20the%20numbers%20on%20top" alt="The interface, the API, the schema underneath it, and the numbers on top" />
</div>

## whoami

<p align="center">
  <img src="assets/terminal-card.svg" width="900" alt="Terminal card: Omar Hassan, full-stack developer in Cairo; BIS at AASTMT, class of 2026, first in class; the stack in more than one layer; what he is exploring now; Cypher, the graduation project" />
</p>

<details>
<summary>plain text</summary>

```
$ whoami
Omar Hassan
full-stack developer, Cairo

$ cat about.txt
BIS, AASTMT - class of 2026, first in class
I teach what I studied: Database Management, Network and Security,
Business Information Systems, and Professional Ethics

$ ls stacks/
React, TypeScript, Python, FastAPI, Node, PHP
PostgreSQL, MongoDB, Oracle, Redis
more than one, and I'm still not picking

$ cat now.txt
fintech, data and BI, security, and what AI is actually good for

$ cat cypher.txt
graduation project: a bug bounty platform
11 modules, I designed the security layer
```

</details>

<p align="center">
  <img src="https://img.shields.io/badge/GPA-3.97%20%2F%204.00-c49a5c?style=flat-square&labelColor=0b0b0c" alt="GPA 3.97 / 4.00" />
  <img src="https://img.shields.io/badge/A%2B-graduation%20project-c49a5c?style=flat-square&labelColor=0b0b0c" alt="A+ graduation project" />
</p>

<p align="center">
  <a href="https://www.omarhassan.me/"><img src="https://img.shields.io/badge/PORTFOLIO-omarhassan.me-c49a5c?style=for-the-badge&labelColor=0b0b0c&logo=googlechrome&logoColor=c49a5c" alt="Portfolio" /></a>
  <a href="https://www.omarhassan.me/assets/omar-hassan-cv-69a05ab7.pdf"><img src="https://img.shields.io/badge/CV-PDF-c49a5c?style=for-the-badge&labelColor=0b0b0c&logo=adobeacrobatreader&logoColor=c49a5c" alt="CV" /></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/omarahassanelkady"><img src="https://img.shields.io/badge/LINKEDIN-omarahassanelkady-c49a5c?style=for-the-badge&labelColor=0b0b0c&logo=linkedin&logoColor=c49a5c" alt="LinkedIn" /></a>
  <a href="mailto:omar.h.elkady@hotmail.com"><img src="https://img.shields.io/badge/EMAIL-omar.h.elkady%40hotmail.com-c49a5c?style=for-the-badge&labelColor=0b0b0c&logo=gmail&logoColor=c49a5c" alt="Email" /></a>
</p>

<p align="center"><img src="assets/divider.svg" width="900" alt="" /></p>


## Cypher

<p align="center">
  <img src="assets/project-cypher.svg" alt="Cypher title card: bug bounty and vulnerability disclosure, a legal path from authorized scope to responsible disclosure" width="100%" />
</p>

Cypher is a bug bounty and vulnerability disclosure platform for small and medium-sized companies in Egypt: a legal way to hack professionally, and a legal way to be told what is broken. A penetration test from a security firm costs more than a small company's IT budget for the year, so it never happens; a researcher who finds a hole has nowhere to take it, because reporting it politely is unrewarded and reporting it loudly is a crime. Cypher is the legal room in between. The company authorises the test in writing, the researcher is verified before they see anything, and both sides are covered by the terms of the programme.

Graduation project, defended in June 2026, built with one teammate. A+ in both project courses, and I designed the security layer.

<p align="center">
  <img src="assets/cypher-chain.svg" width="846" alt="Cypher architecture, layer by layer: React client, FastAPI API, JWT multi-factor access control, KYC and NDA identity checks, a WireGuard testing sandbox, LLM triage with CVSS scoring, and a PostgreSQL payouts ledger with audit logging over the whole chain" />
</p>

**Eleven modules, one chain of custody.** Every module exists to keep one thing true: the report, the identity and the money all point at the same record. That is what makes a bounty programme defensible when a company asks who tested what, when, and who was paid for it.

| # | Module | # | Module |
| --- | --- | --- | --- |
| 01 | User management | 07 | Payment gateway |
| 02 | Document verification | 08 | Payout ledger |
| 03 | Programme and scope | 09 | Reputation system |
| 04 | Report intake | 10 | WireGuard sandbox |
| 05 | CVSS scoring | 11 | Audit logging |
| 06 | Duplicate triage | | |

**The security layer, the part I designed.**

- **Identity before access.** KYC with a liveness check, NDA acceptance and an admin review, all before a target appears on the researcher's screen.
- **Roles scoped to one programme.** JWT multi-factor authentication, and a role that belongs to a programme rather than to the platform.
- **Nothing runs on the live estate.** Testing happens inside a WireGuard tunnel against a mirrored environment, so a find never becomes an outage.
- **Triage that does not wait on a human queue.** An LLM flags duplicates, predicts severity and produces a CVSS score, which a triager confirms or overrides.
- **Money that can be audited.** Payouts run through a PostgreSQL ledger: every movement is a row, and no row is edited in place.
- **A trail over the whole chain.** Audit logging from sign-up to payout, so a company can answer who touched this, and when, without asking anyone.

It is still running in public: **[cypher-seven-sigma.vercel.app](https://cypher-seven-sigma.vercel.app)** is the build that was demonstrated on stage.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,postgresql,react,docker&theme=dark" alt="Python, FastAPI, PostgreSQL, React, Docker" />
</p>

## Other work

<p align="center">
  <img src="assets/project-md-studio.svg" alt="MD Studio title card: local files to Markdown, with Arabic and English OCR" width="100%" />
</p>

### MD Studio

A Windows app that converts files and folders to Markdown, with Arabic and English OCR for images and scanned PDFs. It runs locally while it works and can write conversions into an Obsidian vault. [Repository](https://github.com/omarel-kady/MD-Studio)

There is no screenshot or product demo checked into the repository, and its README says Windows OCR accuracy has not been measured.

<p align="center">
  <img src="assets/project-product-catalog.svg" alt="Product catalog API title card: FastAPI and MySQL, a product record moving into a route" width="100%" />
</p>

### Product-catalog API prototype

An early FastAPI and MySQL product-catalog API prototype, with CRUD and search over products. [Repository](https://github.com/omarel-kady/py-research)

Prototype only: there is no UI, no screenshot, and no authentication or security claim.

### omarhassan.me

[omarhassan.me](https://www.omarhassan.me/) is mine as well: React and TypeScript on Vite, with the CSS written by hand. The CV, the project pages and the gallery all live there.

## Stack

<p align="center"><b>Front end</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=react,ts,js,tailwind,html,css&theme=dark" alt="React, TypeScript, JavaScript, Tailwind, HTML, CSS" />
</p>

<p align="center"><b>Back end</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,nodejs,express,php&theme=dark" alt="Python, FastAPI, Node.js, Express, PHP" />
</p>

<p align="center"><b>Data</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=postgresql,mysql,mongodb,redis&theme=dark" alt="PostgreSQL, MySQL, MongoDB, Redis" />
  <img src="https://api.iconify.design/simple-icons/oracle.svg?color=%23C74634&height=48" height="48" alt="Oracle" />
</p>

<p align="center"><b>And the business side, where the numbers come from</b></p>
<p align="center">
  <img src="https://api.iconify.design/simple-icons/powerbi.svg?color=%23F2C811&height=48" height="48" alt="Power BI" />
  <img src="https://api.iconify.design/simple-icons/tableau.svg?color=%23E97627&height=48" height="48" alt="Tableau" />
  <img src="https://api.iconify.design/simple-icons/microsoftexcel.svg?color=%23217346&height=48" height="48" alt="Excel" />
  <img src="https://api.iconify.design/simple-icons/microsoftaccess.svg?color=%23A4373A&height=48" height="48" alt="Access" />
</p>

## How I build

I build with AI in the loop, on top of the fundamentals rather than instead of them. The fundamentals came first, and they are the reason I can tell when the model is wrong: BIS at AASTMT, first in class with 3.97 / 4.00, the same material I now teach in Database Management (BIS2104), Network and Security (BIS416E), Business Information Systems and Professional Ethics, and an A+ in both of the Cypher project courses.

- **The agent writes, I review.** GitHub Copilot's coding agent has opened pull requests against my own site; I read the diff, check the change on the running page, and merge what holds. Nothing lands because a model said so.
- **Claude Code works against a written rulebook.** I keep a repository of rules, one checkpoint per task, and hooks that block an edit made without one, so an agent cannot change code without recording what it is doing and why.
- **Then it ships.** Everything on this page was built, opened in a browser, and pushed, which is the only way to know it works.

<p align="center"><img src="assets/divider.svg" width="900" alt="" /></p>

## Teaching

Part-time teaching assistant at AASTMT's College of Management and Technology since September 2026. I take sections in Database Management (BIS2104), Network and Security (BIS416E), Business Information Systems, and Professional Ethics, and I run the term-long team database project from MySQL and phpMyAdmin setup to ERD and SQL review.

First in class, class of 2026, and the Academy Medal.
