<div align="center">

# Hi there, I'm Aditya 👋
### **Software Engineer specializing in Distributed Backend Systems & Architecture**

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://adocxwork.github.io/Portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adocxwork/)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/adocxwork)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/adocxwork)

</div>

<br/>

I design and build resilient backend systems—event-driven architectures, highly concurrent APIs, and fault-tolerant microservices—with an uncompromising emphasis on clean code, system performance, and scalability. My engineering philosophy focuses on solving hard problems like **race conditions, database connection exhaustion, idempotency,** and **cache invalidation** under heavy load.

---

## 🚀 Featured Projects

<table bordercolor="#30363d">
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🔗 Linkly</h3>
      <p align="center"><i>Enterprise-Grade Creator Identity Platform</i></p>
      <div align="center">
        <a href="https://linkly-plum.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-success?style=for-the-badge&logo=vercel" alt="Live Demo" /></a>
        <a href="https://github.com/adocxwork/linkly"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github" alt="Source Code" /></a>
      </div>
      <br/>
      A highly scalable, distributed platform engineered to handle unpredictable viral traffic surges without database degradation. Built with <b>Java 21</b> and <b>Spring Boot 3</b>, it utilizes an <b>Event-Driven Analytics Engine</b> via <b>Redis Streams</b> to completely decouple heavy analytical writes from the critical read-path. Features sub-millisecond read latencies backed by <b>Upstash Redis</b>, robust circuit-breaker fallbacks, JWT-secured APIs via HTTP Bearer headers, and dynamic in-memory rate limiting using <b>Bucket4j</b>.
    </td>
    <td width="50%" valign="top">
      <h3 align="center">🛡️ Resilient Checkout API</h3>
      <p align="center"><i>Fault-Tolerant Distributed Checkout Engine</i></p>
      <div align="center">
        <a href="https://github.com/adocxwork/resilient-checkout-api"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github" alt="Source Code" /></a>
      </div>
      <br/>
      An advanced order processing API designed to systematically solve critical distributed e-commerce challenges during high-concurrency checkout operations. Defends against duplicate billing via strict <b>Idempotency Keys</b>, prevents inventory overselling via <b>Pessimistic Locking (SELECT ... FOR UPDATE)</b>, mitigates cascading gateway failures via <b>Resilience4j Circuit Breakers</b>, and prevents connection pool exhaustion by strictly decoupling network calls from database transactions.
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td colspan="2" valign="top">
      <h3 align="center">🛠️ mgit</h3>
      <p align="center"><i>Miniature Version Control System (Built in Go)</i></p>
      <div align="center">
        <a href="https://github.com/adocxwork/minigit"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github" alt="Source Code" /></a>
      </div>
      <br/>
      A fully functional, educational version control system built entirely from scratch to demonstrate core Git internals. Implements <b>content-addressable storage (SHA-1 blobs)</b>, a staging area, a directed acyclic graph (DAG) commit history, and branching. Features a custom <b>intelligent 3-way merge algorithm</b> that detects common ancestors, resolves changes, and generates standard conflict markers. Includes a sleek, reactive Web GUI built with React, compiled and <b>embedded directly into the Go binary</b> using <code>//go:embed</code>.
    </td>
  </tr>
</table>

---

## ⚡ Tech Stack

<div align="center">
  <table bordercolor="#30363d">
    <tr>
      <td width="25%" align="center"><b>Core</b></td>
      <td width="25%" align="center"><b>Backend Frameworks & Tools</b></td>
      <td width="25%" align="center"><b>Databases & Messaging</b></td>
      <td width="25%" align="center"><b>DevOps & Deployment</b></td>
    </tr>
    <tr></tr>
    <tr>
      <td align="center">
        <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
      </td>
      <td align="center">
        <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/REST_API-FF6C37?style=for-the-badge&logo=postman&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white" />
      </td>
      <td align="center">
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
      </td>
      <td align="center">
        <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" /><br/><br/>
        <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" /><br/><br/>
        <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white" />
      </td>
    </tr>
  </table>
</div>

---

## 🏆 Achievements & Problem Solving

- ♞ **Knight Tier on LeetCode** — 458+ problems solved, Contest Rating 1,916, top 4.23% of 883,546+ global competitors
- 🏆 **Flipkart GRiD 6.0 (2024)** — Competed among 4,84,300 participants
- 🏆 **Adobe India Hackathon (2025)** — Competed among 2,62,261 candidates
- 👨‍💻 **Other Platforms:** [Codolio](https://codolio.com/profile/adocxwork) | [GeeksforGeeks](https://www.geeksforgeeks.org/user/adocxwork/) | [CodeChef](https://www.codechef.com/users/adocxwork)

---

<div align="center">
  
  <p>I'm open to backend engineering roles, technical discussions, open source collaboration, and connecting with engineers and founders building interesting things.</p>
  <b>adityagupta.ac@gmail.com</b>
  <br/><br/>
  <sub>📍 Jaunpur, Uttar Pradesh, India – 223101</sub>
</div>
