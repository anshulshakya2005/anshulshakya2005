<div align="center">

<img src="./assets/hero-dossier.svg" width="100%" alt="Naitik Shakya — Systems Dossier" />

<br/><br/>

<p>
  <a href="https://linkedin.com/in/naitik-shakya-a53635335"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0f172a?style=for-the-badge&logo=linkedin&logoColor=22d3ee&labelColor=050811" /></a>
  <a href="mailto:naitikshakya01@gmail.com"><img src="https://img.shields.io/badge/EMAIL-NAITIKSHAKYA01-0f172a?style=for-the-badge&logo=gmail&logoColor=34d399&labelColor=050811" /></a>
  <a href="https://meeting2execution.vercel.app"><img src="https://img.shields.io/badge/FLAGSHIP-MEETING2EXECUTION-052e16?style=for-the-badge&logo=vercel&logoColor=9be9a8&labelColor=050811" /></a>
  <a href="https://prowider-lead-distribution-liard.vercel.app/"><img src="https://img.shields.io/badge/LIVE-PROWIDER-0f172a?style=for-the-badge&logo=nextdotjs&logoColor=818cf8&labelColor=050811" /></a>
  <img src="https://komarev.com/ghpvc/?username=anshulshakya2005&style=for-the-badge&color=0f172a&labelColor=050811&label=DOSSIER+VIEWS" />
</p>

</div>

---

### `01 // THE THESIS`

> Most demos fail at the edges — duplicate submits, racing requests, half-written transactions, hallucinated AI output.  
> **I build from the failure mode backwards**: idempotency keys, atomic transactions, human-in-the-loop gates, and real CI tests first — then clean, fast UI on top.

Currently pursuing **B.Tech IT at IIIT Una (2024–2028)** · **9.18 CGPA (Rank #3)** · **IIT Madras NPTEL Elite — Intro to LLMs (90%, Top 1% of 11,857)** · **650+ LeetCode solved (1608 rating)**.

---

### `02 // SELECTED BLUEPRINTS`

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · Meeting2Execution</h3>
      <sub><code>FASTAPI</code> · <code>REACT 19</code> · <code>PGVECTOR HNSW</code> · <code>GROQ</code></sub>
      <br/><br/>
      Turns raw meeting transcripts into grounded, deduplicated, dependency-ordered GitHub Issues &amp; Jira tickets — and auto-closes tasks when linked PRs merge.
      <ul>
        <li>8k TPM chunked Groq LLM extraction</li>
        <li>384d HNSW semantic memory &amp; dedupe</li>
        <li>Human approval gate (RBAC + HTTP <code>409</code>)</li>
        <li>DAG + idempotent sync · <b>15 pytest passed</b></li>
      </ul>
      <a href="https://meeting2execution.vercel.app"><b>Live Demo ↗</b></a> &nbsp;·&nbsp;
      <a href="https://meeting2execution.onrender.com/docs">Swagger ↗</a> &nbsp;·&nbsp;
      <a href="https://github.com/anshulshakya2005/meeting2execution">Source ↗</a>
    </td>
    <td width="50%" valign="top">
      <h3>02 · Prowider</h3>
      <sub><code>NEXT.JS 15</code> · <code>TYPESCRIPT</code> · <code>MONGODB ATLAS</code></sub>
      <br/><br/>
      Concurrency-safe lead generation &amp; automatic distribution engine with persistent round-robin fairness, live dashboards, and HMAC-secured payment webhooks.
      <ul>
        <li>Native multi-document <b>ACID transactions</b></li>
        <li>Compound unique indexes (zero duplicates)</li>
        <li>HMAC-SHA256 + atomic <code>eventId</code> idempotency</li>
        <li><b>SOLID + 9 GoF patterns</b> · live Mongo 8 CI</li>
      </ul>
      <a href="https://prowider-lead-distribution-liard.vercel.app/"><b>Live Demo ↗</b></a> &nbsp;·&nbsp;
      <a href="https://prowider-lead-distribution-liard.vercel.app/api/health">Health ↗</a> &nbsp;·&nbsp;
      <a href="https://github.com/anshulshakya2005/prowider-lead-distribution">Source ↗</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · Indian Coursera</h3>
      <sub><code>MERN</code> · <code>JWT RBAC</code> · <code>RAZORPAY</code> · <code>CLOUDINARY</code></sub>
      <br/><br/>
      Full-stack LMS with separate student &amp; instructor workspaces, <b>8 MongoDB collections</b>, a 3-stage course builder, Razorpay payments, and Nodemailer flows.
      <br/><br/>
      <a href="https://github.com/anshulshakya2005/Indian_Coursera"><b>Source ↗</b></a>
    </td>
    <td width="50%" valign="top">
      <h3>04 · Product Pagination API</h3>
      <sub><code>NODE.JS</code> · <code>PRISMA</code> · <code>POSTGRESQL</code></sub>
      <br/><br/>
      Cursor-based pagination across <b>200,000+ products</b> with snapshot-time consistency, composite indexes (<code>createdAt</code>, <code>id</code>, <code>category</code>), and 200×1,000 batch seeding.
      <br/><br/>
      <a href="https://github.com/anshulshakya2005/task_pagination"><b>Source ↗</b></a>
    </td>
  </tr>
</table>

> **Open Source / Campus Engineering · Mridang-2k26:** Shipped **12 merged PRs** across **6+ React/Vite/Tailwind modules** — streamlined booking UX and fixed responsive card layouts.

---

### `03 // HOW I THINK (ENGINEERING DECISIONS)`

| Scenario | Typical Shortcut | How I Engineer It |
| :--- | :--- | :--- |
| **Duplicate / Racing Submits** | Frontend button disable + `if` check | Unique compound DB index + atomic conditional update inside ACID transaction |
| **Payment Webhooks** | Trust frontend redirect message | Raw-body HMAC-SHA256 (`timingSafeEqual`) + unique `eventId` claim (`409` on replay) |
| **Notification Failure** | Roll back the whole request | Commit data first, log failure separately, retry idempotently without duplicating work |
| **LLM / RAG Output** | Ship raw prompt JSON to users | Vector dedupe + schema validation + human approval gate before external writes |

---

### `04 // CAPABILITY TELEMETRY`

<div align="center">
  <img src="./assets/telemetry-bars.svg" width="100%" alt="Naitik Shakya Capability Telemetry" />
</div>

---

### `05 // ACTIVITY & COMMIT PULSE`

<div align="center">

<img width="100%" src="https://raw.githubusercontent.com/anshulshakya2005/anshulshakya2005/output/github-snake-dark.svg" alt="Contribution Snake" />

<br/><br/>

<img height="165" src="https://github-readme-stats.vercel.app/api?username=anshulshakya2005&show_icons=true&hide_border=true&bg_color=070d19&title_color=22d3ee&icon_color=34d399&text_color=cbd5e1" alt="GitHub Stats" />
<img height="165" src="https://streak-stats.demolab.com?user=anshulshakya2005&hide_border=true&background=070d19&ring=22d3ee&fire=34d399&currStreakLabel=22d3ee&sideLabels=94a3b8&currStreakNum=f8fafc&sideNums=f8fafc&dates=64748b" alt="GitHub Streak" />

</div>

---

<div align="center">

<sub><b>OPEN TO:</b> Software Engineering Internships · Full-Stack &amp; Applied AI Roles · Interesting Open-Source Collaborations</sub>

<br/>

<sub><code>DOSSIER END // BUILD RELIABILITY FIRST, THEN LET THE AI SHINE.</code></sub>

</div>
