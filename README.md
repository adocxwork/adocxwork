<!-- ═══════════════════════════════ HEADER ═══════════════════════════════ -->

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0d1117,55:1f6feb,100:00d4aa&text=Aditya%20Gupta&fontColor=ffffff&fontSize=66&fontAlignY=36&desc=Backend%20Engineer%20%C2%B7%20Java%20%C2%B7%20Go%20%C2%B7%20PostgreSQL&descSize=18&descAlignY=58&animation=fadeIn" alt="Aditya Gupta" />
</p>

<p align="center">
  <a href="https://adocxwork.github.io/Portfolio/">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=2F81F7&center=true&vCenter=true&width=640&lines=I+build+for+the+failure+path%2C+not+the+happy+path.;Idempotent.+Replay-safe.+Restart-safe.;Lost+ACKs%2C+duplicate+retries%2C+last-unit+races.;LeetCode+Knight+%C2%B7+Top+4.23%25+globally." alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://adocxwork.github.io/Portfolio/"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/adocxwork/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://x.com/adocxwork"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
  <a href="https://leetcode.com/u/adocxwork"><img src="https://img.shields.io/badge/LeetCode-Knight_·_1916-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" /></a>
  <a href="mailto:adityagupta.ac@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<br/>

## `$ whoami`

Most code works on the happy path. I spend my time on the other one:
the **acknowledgement that never arrives**, the **retry that fires twice**, the **last item two people buy at the same millisecond**, the **server that dies mid-payment**.

I write backends in **Java / Spring Boot** and **Go**, treat **PostgreSQL** as the source of truth, and don't call a feature done until a test proves what happens when it breaks.

```yaml
focus:     [backend systems, concurrency, data correctness, failure recovery]
languages: [Java, Go, Python]
shipped:   [Linkly (live), Resilient Checkout API, MiniGit]
believes:  "If it isn't idempotent, it isn't finished."
```

<br/>

## 💥 Failure modes I've already handled

> Every row below is a real scenario from my projects — designed for, implemented, and covered by tests or a smoke run.

| 🔥 What goes wrong | 🛡️ What the system does | 📦 Project |
|---|---|---|
| Redis loses the ACK **after** PostgreSQL already committed the click | Event replays, but a stable UUID + insert-only-if-new keeps the counter **exact** | Linkly |
| Redis goes down completely | Circuit breaker trips, redirects keep serving from PostgreSQL, clicks drain into a bounded 10k-event queue | Linkly |
| Two buyers race for the **last unit** in stock | Product row lock — exactly one wins, zero overselling | Checkout API |
| A client retries the same checkout | Customer-scoped idempotency key under an advisory lock returns the **same order**, even after stock hits 0 | Checkout API |
| Payment succeeds, response is lost, **API restarts** | Recovery worker reads the ledger by order ID and settles `PAID` with the **original** payment reference — no second charge | Checkout API |
| Payment is declined while two finalizers run concurrently | Order-row lock — stock is restored **exactly once** | Checkout API |
| Password changed / account suspended | Token-version bump revokes every earlier JWT instantly | Linkly |
| A branch switch would overwrite an untracked file | Checkout refuses before touching disk; backups roll back on filesystem errors | MiniGit |

<br/>

## 🚀 Things I've built

### 🔗 [Linkly](https://github.com/adocxwork/linkly) — link-in-bio + URL shortener with an event-driven analytics pipeline

<p>
  <a href="https://linkly-plum.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://linkly-plum.vercel.app/p/adocxwork"><img src="https://img.shields.io/badge/My_Profile_on_Linkly-1f6feb?style=for-the-badge&logo=linktree&logoColor=white" /></a>
  <a href="https://linkly-amwf.onrender.com/swagger-ui/index.html"><img src="https://img.shields.io/badge/API_Explorer-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" /></a>
  <a href="https://github.com/adocxwork/linkly"><img src="https://img.shields.io/badge/Source-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

`Java 21` `Spring Boot` `Spring Security` `PostgreSQL` `Redis Streams` `Resilience4j` `Flyway` `React` `Docker` `GitHub Actions`

A full-stack platform where creators publish a public profile, mint short links with custom aliases, and watch per-link analytics — 30-day history, devices, browsers, countries, unique visitors — plus an anonymous-message inbox and an admin console.

- **Redirects never wait on analytics.** `GET /r/{code}` resolves through an indexed PostgreSQL lookup and returns `302` immediately; the click is handed to a background publisher.
- **Analytics are replay-safe.** Each click carries a UUID; the event insert and counter increment share one transaction, and the worker ACKs Redis only after commit.
- **Survives a Redis outage.** Circuit breaker + bounded in-memory fallback queue — links keep working while the stream is down.
- **Revocable, account-scoped auth.** JWTs are validated against account UUID, token version, and state, so a recycled username can never inherit an old account's access.
- **Stable cursor pagination** on `(created_at, id)` with a composite index, and GeoIP enrichment batched *outside* the write transaction so a flaky provider can't block a click.

<sub><b>VERIFIED BY</b></sub>

- **68 backend tests**, integration-tested against a real PostgreSQL
- **CI runs the suite with Redis switched off**, so the fallback path is proven on every push
- **End-to-end smoke run:** TLS Redis → live GeoJS → PostgreSQL → ACK

<details>
<summary><b>🔍 How a click travels through the system</b></summary>
<br/>

```mermaid
flowchart LR
    V([Visitor]) -->|"GET /r/{code}"| API[Spring Boot API]
    API -->|indexed lookup| PG[(PostgreSQL)]
    API -->|302 redirect| V
    API -.->|click event| RS[[Redis Streams]]
    API -.->|"Redis down: breaker open"| LQ[["Bounded local queue (10k)"]]
    RS --> W["Stream worker (batch 100)"]
    LQ --> W
    W -->|"insert event + bump counter, one txn"| PG
    W -.->|ACK after commit| RS
```

</details>

<br/>

### 🛡️ [Resilient Checkout API](https://github.com/adocxwork/resilient-checkout-api) — checkout that survives a crash mid-payment

<p>
  <a href="https://github.com/adocxwork/resilient-checkout-api"><img src="https://img.shields.io/badge/Source-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://github.com/adocxwork/resilient-checkout-api/blob/main/docs/architecture.md"><img src="https://img.shields.io/badge/Architecture_Notes-1f6feb?style=for-the-badge&logo=readthedocs&logoColor=white" /></a>
</p>

`Java 21` `Spring Boot 4` `PostgreSQL` `Hibernate` `Resilience4j` `Flyway` `Docker Compose` `GitHub Actions`

Buyers retry. Buyers race. Payments succeed while the response vanishes. This service is built around exactly those three problems.

- **Two locks, two jobs.** A transaction-scoped advisory lock serializes retries of the *same* request; a product row lock protects stock across *different* checkouts.
- **Reserve → pay → finalize** as separate transactions, with payment calls kept out of DB transactions so a slow gateway never pins a connection.
- **Uncertainty is a state, not an error.** A lost response leaves the order `PAYMENT_PENDING`; a leased, batched recovery worker reconciles it against a durable ledger keyed by order ID.
- **Compensation done right.** Confirmed declines restore stock in the same transaction that marks the order `FAILED` — exactly once, even under concurrent finalizers.
- **The database enforces the rules too:** uniqueness on idempotency keys, non-negative inventory, valid state transitions — all versioned with Flyway.

<sub><b>VERIFIED BY</b></sub>

- **14 tests, 11 of them PostgreSQL integration:** last-unit contention, concurrent replays, customer isolation, recovery
- **Crash drill in Docker:** API stopped mid-payment → restarted → order settled `PAID` with the original reference

<details>
<summary><b>🔍 The lost-response recovery, step by step</b></summary>
<br/>

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as Checkout API
    participant DB as PostgreSQL
    participant L as Payment ledger
    participant W as Recovery worker
    C->>API: POST /api/orders + Idempotency-Key
    API->>DB: advisory lock, row lock, reserve stock
    DB-->>API: PAYMENT_PENDING committed
    API->>L: charge (idempotency = order id)
    L--xAPI: response lost, API goes down
    Note over API: restart
    W->>DB: claim due order with a lease
    W->>L: look up by order id
    L-->>W: already charged, original reference
    W->>DB: lock order, mark PAID with same reference
```

</details>

<br/>

### 🌿 [MiniGit](https://github.com/adocxwork/minigit) — a version-control system, from scratch, in Go

<p>
  <a href="https://github.com/adocxwork/minigit"><img src="https://img.shields.io/badge/Source-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

`Go` `Cobra` `React` `TypeScript` `Vite` `go:embed` `GitHub Actions`

Built to understand Git by rebuilding its core: content-addressed storage, a staging index, a commit DAG, branches, merges and resets — driven from a CLI **or** a React dashboard that ships *inside* the Go binary.

- **Content-addressed blob store** — identical file contents are stored once and shared across paths and commits.
- **Real staging semantics** — status diffs HEAD↔index and index↔worktree, including tracked deletions.
- **Three-way merge over the commit graph** — ancestry checks, fast-forwards, two-parent merge commits, explicit conflict resolution.
- **`reset --soft | --mixed | --hard`** and checkout by branch or full commit ID.
- **Checkout that can't eat your work** — detects untracked collisions, verifies incoming blobs, keeps backups for rollback.
- **One engine, two interfaces** — the dashboard and CLI share the same core under one repository lock; the local API binds to loopback and validates host and origin.

<sub><b>VERIFIED BY</b></sub>

- **13 Go tests** across the core engine and HTTP API
- **Cross-platform CI:** lints and builds the frontend, tests and vets Go, and builds the embedded binary on Linux and Windows

<details>
<summary><b>🔍 How the three-way merge decides</b></summary>
<br/>

| Base | Ours | Theirs | Result |
|:---:|:---:|:---:|---|
| A | B | A | keep **B** (only we changed it) |
| A | A | C | take **C** (only they changed it) |
| A | B | C | ⚠️ **conflict** — both changed it |
| A | ∅ | A | keep the **deletion** |

</details>

<br/>

## 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,go,py,spring,postgres,mysql,mongodb,redis,docker,githubactions,react,ts,vite,git,linux,postman&perline=8" alt="Tech stack" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white" />
  <img src="https://img.shields.io/badge/Resilience4j-1f6feb?style=flat-square" />
  <img src="https://img.shields.io/badge/Bucket4j-1f6feb?style=flat-square" />
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis_Streams-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" />
  <img src="https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white" />
  <img src="https://img.shields.io/badge/Mockito-78A641?style=flat-square" />
  <img src="https://img.shields.io/badge/OpenAPI-85EA2D?style=flat-square&logo=swagger&logoColor=black" />
  <img src="https://img.shields.io/badge/Cobra-00ADD8?style=flat-square&logo=go&logoColor=white" />
</p>

<br/>

## ⚔️ Competitive programming

<table align="center">
  <tr>
    <td align="center" width="160"><h3>1,916</h3><sub>Contest rating</sub></td>
    <td align="center" width="160"><h3>♞ Knight</h3><sub>LeetCode tier</sub></td>
    <td align="center" width="160"><h3>Top 4.23%</h3><sub>of 883K+ globally</sub></td>
    <td align="center" width="160"><h3>458+</h3><sub>Problems solved</sub></td>
    <td align="center" width="160"><h3>55</h3><sub>Rated contests</sub></td>
  </tr>
</table>

<p align="center">
  <a href="https://leetcode.com/u/adocxwork">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://leetcard.jacoblin.cool/adocxwork?theme=dark&font=JetBrains%20Mono&ext=contest&border=0&radius=12" />
      <img src="https://leetcard.jacoblin.cool/adocxwork?theme=light&font=JetBrains%20Mono&ext=contest&border=0&radius=12" alt="LeetCode stats" />
    </picture>
  </a>
</p>

<p align="center">
  🏁 <b>Flipkart GRiD 6.0</b> <sub>(2024 · 484K+ participants)</sub> &nbsp;·&nbsp;
  🏁 <b>Adobe India Hackathon</b> <sub>(2025 · 262K+ participants)</sub>
  <br/><br/>
  <a href="https://codolio.com/profile/adocxwork">Codolio</a> ·
  <a href="https://www.geeksforgeeks.org/user/adocxwork/">GeeksforGeeks</a> ·
  <a href="https://www.codechef.com/users/adocxwork">CodeChef</a>
</p>

<br/>

<!-- ═══════════════════════════════ FOOTER ═══════════════════════════════ -->

<p align="center">
  <i>Want to argue about exactly-once delivery, database internals, or why your retry isn't idempotent?</i>
  <br/>
  <a href="mailto:adityagupta.ac@gmail.com"><b>adityagupta.ac@gmail.com</b></a> &nbsp;·&nbsp; 📍 India
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=0:00d4aa,45:1f6feb,100:0d1117" />
</p>
