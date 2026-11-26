<h1 align="center">Aditya Gupta</h1>

<p align="center"><strong>Backend Software Engineer · Java &amp; Spring Boot</strong></p>

<p align="center">
  <a href="https://adocxwork.github.io/Portfolio/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-1F4D80?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/adocxwork/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&amp;logo=linkedin&amp;logoColor=white"></a>
  <a href="mailto:adityagupta.ac@gmail.com"><img alt="Email Aditya" src="https://img.shields.io/badge/Email-30363D?style=flat-square&amp;logo=gmail&amp;logoColor=white"></a>
</p>

I build APIs and background workers with Java, Spring Boot, and PostgreSQL. I’m interested in what happens when a request retries, an event arrives twice, or a service restarts before it finishes processing a request.

I’m pursuing a B.Tech in Computer Science & Engineering at Jaypee University of Engineering and Technology and expect to graduate in May 2027.

## Selected projects

### [Resilient Checkout API](https://github.com/adocxwork/resilient-checkout-api)

**Recovered a simulated payment after an API restart.** When checkout lost the response, a worker settled the pending order using the original payment reference in PostgreSQL. The suite includes 11 PostgreSQL integration tests for cases such as concurrent orders and repeat requests.

`Java 21` · `Spring Boot 4.1` · `PostgreSQL` · `Resilience4j` · `Docker Compose`

[Architecture](https://github.com/adocxwork/resilient-checkout-api/blob/main/docs/architecture.md) · [Run the demo locally](https://github.com/adocxwork/resilient-checkout-api#quick-start)

### [Linkly](https://github.com/adocxwork/linkly)

**Built a URL shortener with replay-safe click analytics.** Redirects resolve from PostgreSQL while Redis Streams queues clicks for background processing. The worker records each event and its counter update in one transaction, so a replay leaves click totals unchanged. The project recorded 68 passing backend tests at [`32a0349`](https://github.com/adocxwork/linkly/commit/32a0349).

`Java 21` · `Spring Boot 4.1` · `PostgreSQL` · `Redis Streams` · `React`

[Live public profile](https://linkly-plum.vercel.app/p/adocxwork) · [Technical walkthrough](https://github.com/adocxwork/linkly/blob/main/PROJECT_DOCUMENTATIONS.md)

### [MiniGit](https://github.com/adocxwork/minigit)

**Built a local version-control engine in Go.** It stores file contents by hash, merges branches with a file-level three-way merge, and detects untracked-file collisions before checkout. The CLI and the embedded browser dashboard share the same engine.

`Go` · `Cobra` · `React` · `TypeScript`

[Dashboard preview](https://github.com/adocxwork/minigit/blob/main/docs/dashboard.png) · [Build and run](https://github.com/adocxwork/minigit#build-once)

## Technical stack

- **Backend** · Java, Go, Spring Boot, Spring Security, Spring Data JPA, REST, OpenAPI
- **Data & messaging** · PostgreSQL, Redis Streams, Flyway
- **Testing & delivery** · JUnit 5, Mockito, Docker Compose, GitHub Actions

[**LeetCode Knight**](https://leetcode.com/u/adocxwork/) · 1,916 contest rating
