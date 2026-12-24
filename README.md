<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:0b0b0c,100:241d14&height=170&section=header&text=Omar%20Hassan&fontSize=50&fontColor=f3eee4&fontAlignY=38&desc=Full-stack%20web%20developer&descAlignY=62&descSize=16" alt="Omar Hassan, full-stack web developer" width="100%" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3000&pause=2200&color=C49A5C&center=true&vCenter=true&width=700&height=38&lines=React%20and%20TypeScript%20on%20the%20front%2C%20Python%20and%20FastAPI%20behind%20it;BIS%20graduate%2C%20first%20in%20class%20of%202026%20%C2%B7%20teaching%20assistant%20at%20AASTMT;The%20business%20degree%20and%20the%20teaching%20are%20what%20make%20it%20more%20than%20code" alt="Full-stack web developer, React and TypeScript on the front, Python and FastAPI behind it" />
</div>

<p align="center">
  I work across the stack: the interface, the API, the schema underneath it, and the numbers on top. The BIS degree and the teaching keep the business side in view, and I am in no hurry to pick one layer and stay there.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/1st%20in%20class-2026-c49a5c?style=flat-square&labelColor=0b0b0c" alt="First in class, 2026" />
  <img src="https://img.shields.io/badge/GPA-3.97%20%2F%204.00-c49a5c?style=flat-square&labelColor=0b0b0c" alt="GPA 3.97 / 4.00" />
  <img src="https://img.shields.io/badge/A%2B-graduation%20project-c49a5c?style=flat-square&labelColor=0b0b0c" alt="A+ graduation project" />
  <img src="https://img.shields.io/badge/Cairo-Egypt-c49a5c?style=flat-square&labelColor=0b0b0c" alt="Cairo, Egypt" />
</p>

<p align="center">
  <a href="https://www.omarhassan.me/"><img src="https://img.shields.io/badge/PORTFOLIO-omarhassan.me-c49a5c?style=for-the-badge&labelColor=0b0b0c&logo=googlechrome&logoColor=c49a5c" alt="Portfolio" /></a>
  <a href="https://www.omarhassan.me/assets/omar-hassan-cv.pdf"><img src="https://img.shields.io/badge/CV-PDF-c49a5c?style=for-the-badge&labelColor=0b0b0c&logo=adobeacrobatreader&logoColor=c49a5c" alt="CV" /></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/omarahassanelkady"><img src="https://img.shields.io/badge/LINKEDIN-omarahassanelkady-c49a5c?style=for-the-badge&labelColor=0b0b0c&logo=linkedin&logoColor=c49a5c" alt="LinkedIn" /></a>
  <a href="mailto:omar.h.elkady@hotmail.com"><img src="https://img.shields.io/badge/EMAIL-omar.h.elkady%40hotmail.com-c49a5c?style=for-the-badge&labelColor=0b0b0c&logo=gmail&logoColor=c49a5c" alt="Email" /></a>
</p>

<p align="center"><img src="assets/divider.svg" width="900" alt="" /></p>

## whoami

<p align="center">
  <img src="assets/whoami.svg" width="820" alt="Terminal session: whoami, the stack by layer, what I am exploring, and contact details" />
</p>

## Cypher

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

The same thing, typed out:

```ts
const omar: Developer = {
  name: "Omar Hassan",
  role: "full-stack web developer",
  based: "Cairo, Egypt",
  education: "BIS, AASTMT, class of 2026 - first in class, 3.97 / 4.00",
  teaches: ["Database Management", "Network and Security", "Professional Ethics"],
  stack: {
    frontEnd: ["React", "TypeScript", "Tailwind CSS"],
    backEnd: ["Python", "FastAPI", "Node.js", "Express", "PHP"],
    data: ["PostgreSQL", "MySQL", "MongoDB", "Oracle", "Redis"],
    business: ["Power BI", "Tableau", "Excel", "Access"],
  },
  currentlyExploring: [
    "digital banking and fintech",
    "data and business intelligence",
    "security",
    "what AI is actually good for",
  ],
  links: {
    site: "https://www.omarhassan.me",
    cv: "https://www.omarhassan.me/assets/omar-hassan-cv.pdf",
    linkedin: "https://www.linkedin.com/in/omarahassanelkady",
    email: "omar.h.elkady@hotmail.com",
  },
};
```

## How I build

I build with AI in the loop, on top of the fundamentals rather than instead of them. The fundamentals came first, and they are the reason I can tell when the model is wrong: BIS at AASTMT, first in class with 3.97 / 4.00, the same material I now teach in Database Management and Network and Security, and an A+ in both of the Cypher project courses.

- **The agent writes, I review.** GitHub Copilot's coding agent has opened pull requests against my own site; I read the diff, check the change on the running page, and merge what holds. Nothing lands because a model said so.
- **Claude Code works against a written rulebook.** I keep a repository of rules, one checkpoint per task, and hooks that block an edit made without one, so an agent cannot change code without recording what it is doing and why.
- **Then it ships.** Everything on this page was built, opened in a browser, and pushed, which is the only way to know it works.

## Currently exploring

Digital banking and fintech, data and business intelligence, security, and what AI is actually good for.

<p align="center"><img src="assets/divider.svg" width="900" alt="" /></p>

## Teaching

Part-time teaching assistant at AASTMT's College of Management and Technology since September 2026. I take sections in Database Management, Network and Security, and Professional Ethics, plus an Office applications section covering Excel, Word, Access and PowerPoint, and I run the term-long team database project from MySQL and phpMyAdmin setup to ERD and SQL review.
