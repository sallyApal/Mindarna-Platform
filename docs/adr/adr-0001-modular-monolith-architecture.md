# ADR-0001: Modular Monolith with Clean Architecture, PostgreSQL, and Next.js

Status: Accepted - 2026-11-17 | Owner: Min Darna Core Engineering Team

## Context
What forces this decision?
- **Business Model & Market Nature:** Min Darna is an early-stage startup marketplace for Palestinian local producers, home-based businesses, and artisans. Speed to market, low infrastructure costs, and high engineering agility are critical.
- **Core Domain Requirements:** As detailed in `02-spec.md` and `03-domain.md`, the platform requires strict transaction safety for financial workflows (deposits / العربون, customer store credit / رصيد الزبون, cancellations, and refunds), strict state machine enforcement for order lifecycles, two-way ratings, and governance rules (3-cancellation review).
- **Quality Attributes (NFRs from `02-spec.md`):**
  - **NFR-01 (Performance & Responsiveness):** Page load < 2s over 3G/4G networks; automated WebP image compression for handcrafted product photos.
  - **NFR-02 (Security & Privacy):** Encrypted transit (HTTPS), PCI-DSS compliance isolation for payment gateways, safe password hashing (Argon2id/BCrypt), and transactional isolation.
  - **NFR-03 (Availability & ACID Reliability):** Financial integrity with zero balance loss or race conditions on customer wallets and deposit locks.
  - **NFR-04 (Usability & Accessibility):** Mobile-first responsive UI, native Arabic RTL support, and high SEO visibility for artisan public catalogs.
  - **NFR-05 (Maintainability & Scalability):** Clean separation of concerns to allow future expansion (multi-branch support, medium enterprises) without costly rewrites.
- **Team Size & Operational Complexity:** Small engineering team unable to afford the DevOps overhead of container orchestrators, distributed tracing, network latency, and eventual consistency debugging inherent to microservices.

## Options Considered

1. **Microservices Architecture:**
   - *Pros:* Independent deployment, horizontal scalability per service, independent tech stacks.
   - *Cons:* Extremely high operational overhead for an MVP; distributed transaction complexity (Saga / 2PC) for wallet balances and order deposit checks; high infrastructure cost; overkill for current scale (< 500 concurrent users).

2. **Traditional Layered Monolith (Spaghetti Monolith):**
   - *Pros:* Simplest to start, fast initial prototype.
   - *Cons:* Tightly couples business logic across different features; high risk of business rules bleeding into presentation or data layers; becomes unmaintainable quickly as financial, governance, and review policies grow.

3. **Modular Monolith with Clean Architecture, PostgreSQL, and Next.js (Chosen):**
   - *Pros:* 
     - Clear domain boundaries matching the Bounded Contexts identified in `03-domain.md`.
     - In-process module calls and domain events eliminate network latency and distributed data issues.
     - Single relational database (PostgreSQL) provides native ACID transactions for customer credits and order deposits.
     - Next.js provides server-side rendering (SSR/SSG) for public catalogs (SEO) and fast mobile PWA-ready experiences over local 3G/4G connections.
     - Low infrastructure footprint and simplified CI/CD pipeline.
     - High future-proofing: individual modules can be extracted into microservices later if scaling demands it.
   - *Cons:* Requires discipline to avoid cross-module database foreign keys or direct internal class coupling.

## Decision
We chose the **Modular Monolith** architecture utilizing **Clean Architecture** principles inside each domain module, backed by a **PostgreSQL** relational database and a high-performance **Next.js** frontend.

## Consequences
- **Positive:**
  - Guaranteed transactional consistency (ACID) for customer balance debits/credits and deposit reservations within standard database transactions.
  - Rapid development velocity and fast time-to-market for the MVP launch.
  - Optimized public discovery and SEO for Palestinian local sellers via Next.js SSR/ISR.
  - Clear codebase structure aligned directly with business domains (`orders`, `catalog`, `finance`, `trust`, `identity`, `governance`).
  - Low hosting and infrastructure costs.
- **Negative / Trade-offs:**
  - Deployment is unified: deploying a fix to the catalog module restarts the entire monolith.
  - Module isolation must be strictly enforced via code reviews and linting rules (e.g., dependency-cruiser or ESLint boundaries) to prevent modules from directly accessing each other's database tables or private domain models.

<!-- Rule: once Accepted, never edit; write a new ADR that supersedes this one -->
