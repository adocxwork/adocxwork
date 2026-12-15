# Aditya Gupta

I build backend services and developer tools in **Java and Go**. These projects are how I explore what happens when two requests compete for the same data, a response goes missing, or a file update fails halfway through.

## Selected projects

### [Resilient Checkout API](https://github.com/adocxwork/resilient-checkout-api)

*Java 21 · Spring Boot · PostgreSQL · Flyway · Resilience4j · Docker Compose*

A checkout API that protects inventory under concurrent orders and recovers when a simulated payment succeeds but its response is lost.

- **Duplicate requests and stock contention.** Customer-scoped idempotency keys let clients retry without creating a second order. PostgreSQL product row locks prevent competing orders from overselling inventory.
- **Payment recovery.** A scheduled worker uses a durable payment ledger to settle pending orders with the original payment reference. Confirmed declines restore stock in the same transaction that marks the order failed.
- **Verification.** PostgreSQL integration tests cover concurrent checkouts, payment recovery, and legacy schema migration. CI also checks scheduled recovery over HTTP in Docker Compose.

### [Linkly](https://github.com/adocxwork/linkly)

*Java 21 · Spring Boot · PostgreSQL · Redis Streams · React · Vite*

A link-in-bio app with editable short URLs, per-link analytics, and a private inbox. Creators can also display an optional UPI QR code on their public profile.

- **Redirects and click collection.** The API returns a `302` using the current destination and queues clicks for background processing. A bounded in-memory queue serves as a fallback when Redis is unavailable. Buffered clicks can be lost on restart.
- **Replay-safe counters.** The worker acknowledges Redis after PostgreSQL commits the batch. Event UUIDs prevent redelivered clicks from incrementing counters again.
- **Account-scoped access.** Private links, analytics, and messages are scoped to account UUIDs. Versioned JWTs let password changes and global sign-out invalidate earlier sessions.

### [MiniGit](https://github.com/adocxwork/minigit)

*Go · Cobra · React · TypeScript · Vite*

A local version control system with a Cobra CLI and a React dashboard embedded in the Go executable. Both interfaces use the same repository engine and share a repository lock.

- **Snapshots and staging.** A content-addressed blob store reuses identical file contents across commits. A separate staging index records the next snapshot, including tracked deletions.
- **Branching and merging.** The engine walks the commit graph to find a merge base, supports fast-forwards, and performs file-level three-way merges with explicit conflict resolution.
- **Worktree updates.** Checkout and hard reset check for untracked collisions and verify incoming blobs before replacing files. The engine keeps backups to support rollback if an update fails.

## Connect

If you’re building backend services or developer tools, I’d be glad to compare notes or collaborate. I’m open to new software engineering opportunities. [Connect on LinkedIn](https://www.linkedin.com/in/adocxwork/)
