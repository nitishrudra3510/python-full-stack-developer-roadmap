# Python Full-Stack Developer Roadmap (2026–2027)

> A practical, project-based path from programming fundamentals to building, testing, securing, deploying, and maintaining production-ready web applications with Python.
>
> **Primary stack:** Python · FastAPI · React · TypeScript · PostgreSQL · SQLAlchemy · Docker · GitHub Actions · Cloud deployment
>
> **Learning horizon:** approximately 6–9 months at 10–15 focused hours per week. This is a planning estimate, not a job guarantee. Move faster or slower based on your existing skills and the depth of your projects.

---

## Table of contents

- [1. What a Python full-stack developer does](#1-what-a-python-full-stack-developer-does)
- [2. Recommended technology stack](#2-recommended-technology-stack)
- [3. Roadmap at a glance](#3-roadmap-at-a-glance)
- [4. Detailed learning path](#4-detailed-learning-path)
  - [Phase 0 — Developer setup and web foundations](#phase-0--developer-setup-and-web-foundations)
  - [Phase 1 — Python programming](#phase-1--python-programming)
  - [Phase 2 — Computer science and problem solving](#phase-2--computer-science-and-problem-solving)
  - [Phase 3 — Frontend development](#phase-3--frontend-development)
  - [Phase 4 — Backend engineering with FastAPI](#phase-4--backend-engineering-with-fastapi)
  - [Phase 5 — Databases and data access](#phase-5--databases-and-data-access)
  - [Phase 6 — Testing, quality and debugging](#phase-6--testing-quality-and-debugging)
  - [Phase 7 — Security and production readiness](#phase-7--security-and-production-readiness)
  - [Phase 8 — Deployment, containers and CI/CD](#phase-8--deployment-containers-and-cicd)
  - [Phase 9 — Advanced backend and system design](#phase-9--advanced-backend-and-system-design)
  - [Phase 10 — AI-enabled application development](#phase-10--ai-enabled-application-development)
  - [Phase 11 — Portfolio, interviews and job readiness](#phase-11--portfolio-interviews-and-job-readiness)
- [5. Django and Flask: when to learn them](#5-django-and-flask-when-to-learn-them)
- [6. Portfolio projects](#6-portfolio-projects)
- [7. Suggested weekly study routine](#7-suggested-weekly-study-routine)
- [8. Job-ready skill checklist](#8-job-ready-skill-checklist)
- [9. Common mistakes to avoid](#9-common-mistakes-to-avoid)
- [10. Official learning resources](#10-official-learning-resources)
- [11. How to use this roadmap](#11-how-to-use-this-roadmap)

---

## 1. What a Python full-stack developer does

A full-stack developer works across the application that users see and the systems that power it.

- **Frontend:** builds accessible, responsive user interfaces in the browser.
- **Backend:** implements business rules, APIs, authentication, validation and integrations.
- **Database:** stores, relates, retrieves and protects application data.
- **Delivery and operations:** tests, packages, deploys and monitors the application.

A typical request travels through this path:

```text
Browser (React + TypeScript)
        |
        | HTTPS / JSON request
        v
Python API (FastAPI)
        |
        | validation + business rules
        v
Data access layer (SQLAlchemy)
        |
        | SQL
        v
PostgreSQL
        |
        v
JSON response -> Browser updates the UI
```

Production systems may also use a reverse proxy, cache, background worker, object storage, monitoring and a cloud platform. Learn the core path first; add infrastructure when a project needs it.

## 2. Recommended technology stack

| Area | Main choice | Also understand | Priority |
|---|---|---|---|
| Language | Python 3 | Type hints, packaging, virtual environments | Essential |
| Web foundations | HTTP, HTML, CSS, browser APIs | DNS, TLS, cookies, CORS | Essential |
| Frontend | JavaScript, TypeScript, React | Vite, React Router, accessible UI | Essential |
| API backend | FastAPI | Django REST Framework, Flask concepts | Essential / optional |
| Validation | Pydantic | Request and response schemas | Essential |
| Database | PostgreSQL | SQLite for local learning; MySQL concepts | Essential |
| ORM and migrations | SQLAlchemy 2.x, Alembic | Django ORM | Essential for this stack |
| API contract | REST, OpenAPI | GraphQL concepts | Essential / optional |
| Testing | pytest, HTTPX, React Testing Library | Playwright | Essential |
| Code quality | Ruff, formatters, type checking | pre-commit | Essential |
| Version control | Git, GitHub | Pull requests, code review | Essential |
| Containers | Docker, Compose | Kubernetes concepts later | Essential / later |
| CI/CD | GitHub Actions | Build, test, deploy workflows | Essential |
| Hosting | One cloud or platform host | AWS, Azure or GCP concepts | Choose one |
| Observability | Structured logs, health checks | Sentry, OpenTelemetry, metrics | Essential / later |
| Cache and jobs | Redis, task queue | Celery or Dramatiq | Later |
| AI features | Model APIs, embeddings, retrieval | Evaluation and guardrails | Optional specialisation |

**Do not learn every alternative at once.** Become confident with one coherent stack. Learn a second framework only after you can independently build and deploy an application with the first.

## 3. Roadmap at a glance

| Phase | Focus | Suggested duration | Evidence of learning |
|---|---|---:|---|
| 0 | Tools and web foundations | 1 week | Git repo and HTTP notes |
| 1 | Python programming | 3–4 weeks | CLI application and clean modules |
| 2 | CS basics and problem solving | Ongoing, 2–3 weeks focused | Tested data-structure exercises |
| 3 | HTML, CSS, JS, TypeScript, React | 4–6 weeks | Responsive frontend |
| 4 | FastAPI and REST API design | 3–4 weeks | Documented CRUD API |
| 5 | PostgreSQL, SQLAlchemy, Alembic | 2–3 weeks | Persistent relational data |
| 6 | Automated testing and quality | 2 weeks | Repeatable test suite and CI checks |
| 7 | Security and production readiness | 1–2 weeks | Secure, validated API |
| 8 | Docker, cloud and CI/CD | 2–3 weeks | Public deployment and pipeline |
| 9 | Advanced backend and system design | 2–4 weeks | Background jobs, cache, design docs |
| 10 | AI-enabled features | 1–3 weeks optional | Evaluated AI feature |
| 11 | Portfolio and interview preparation | Ongoing | 2–3 polished projects |

Durations overlap with practice. A learner who already knows React, SQL or Python should assess those skills and spend more time on gaps rather than repeat everything.

---

## 4. Detailed learning path

### Phase 0 — Developer setup and web foundations

**Learn**

- Install and use VS Code (or another IDE), a terminal, Python, Node.js and Git.
- Navigate folders, use shell commands, understand files, processes and ports.
- Git essentials: `init`, `clone`, `status`, `add`, `commit`, `pull`, `push`, branches and merge conflicts.
- GitHub: repositories, README files, issues, pull requests, reviews and `.gitignore`.
- Web basics: client/server, browser, DNS, domains, HTTP/HTTPS, request/response, headers, status codes and JSON.
- HTTP methods: GET, POST, PUT, PATCH and DELETE; understand idempotency at a basic level.
- Use browser developer tools and an API client such as the built-in FastAPI docs, Postman or Bruno.

**Practice**

1. Create a GitHub repository with a clear README.
2. Make a small request to a public API and inspect its JSON response.
3. Identify common status codes: 200, 201, 204, 400, 401, 403, 404, 409, 422 and 500.
4. Use a branch and pull request for a small documentation change.

**Exit check:** Explain what happens when a browser sends an HTTPS request to an API and how a JSON response reaches the page.

### Phase 1 — Python programming

**Core syntax**

- Variables, naming, comments and basic input/output.
- Built-in types: `int`, `float`, `str`, `bool`, `None`.
- Collections: list, tuple, set and dictionary; indexing, slicing and comprehensions.
- Operators, conditions, `for` and `while` loops.
- Functions, parameters, return values, scope, lambdas and docstrings.
- Exception handling: `try`, `except`, `else`, `finally`, custom exceptions.

**Practical Python**

- Modules, packages, imports and project structure.
- Virtual environments (`venv`) and dependency management (`pip`).
- Read/write files, JSON, CSV and paths with `pathlib`.
- Object-oriented programming: classes, objects, inheritance, composition and properties.
- Iterators, generators, decorators and context managers.
- Type hints, `dataclasses`, `Enum` and modern Python typing.
- Logging, debugging, configuration and environment variables.
- Intro to asynchronous programming: `async`, `await`, event loop and when async helps.

**Build:** a command-line expense tracker or library manager that reads/writes JSON, validates input, handles errors and separates code into modules.

**Exit check:** create a small Python application without copying a tutorial, explain its modules and write functions with type hints.

### Phase 2 — Computer science and problem solving

Do not delay application building until you have mastered every algorithm. Practice these alongside the roadmap.

- Complexity: Big-O time and space; reason about trade-offs.
- Strings, arrays/lists, hash maps/dictionaries and sets.
- Stacks, queues, linked-list concepts and recursion.
- Searching and sorting; binary search.
- Trees, heaps and graphs at an introductory level.
- Basic SQL and data modelling problems.
- Debugging: reproduce, isolate, inspect, fix and add a regression test.

**Practice target:** 3–5 carefully understood problems each week. Write down the approach and complexity; do not memorise solutions without understanding them.

### Phase 3 — Frontend development

#### A. HTML and CSS

- Semantic HTML, forms, labels, validation and accessible structure.
- CSS selectors, box model, cascade, specificity and custom properties.
- Flexbox, Grid, positioning, responsive layouts and media queries.
- Accessible colour contrast, keyboard navigation and focus states.
- Browser layout basics and image/font optimisation.

**Build:** a responsive portfolio page with About, Skills, Projects, Resume and Contact sections.

#### B. JavaScript

- Variables (`const`, `let`), types, operators and control flow.
- Functions, arrays, objects, destructuring and modules.
- DOM, events, forms and browser storage basics.
- Promises, `async/await`, `fetch`, JSON and error handling.
- ES modules, npm, package scripts and browser debugging.
- Understand closures, scope and the event loop at a practical level.

**Build:** a task tracker that consumes a mock REST API and handles loading, empty and error states.

#### C. TypeScript

- Primitive and union types, arrays, object types and type aliases.
- Interfaces, generics, narrowing and utility types.
- Typing props, events, API responses and component state.
- Strict compiler settings; avoid `any` unless there is a justified boundary.

#### D. React

- Components, JSX, props, state and event handling.
- Hooks: `useState`, `useEffect`, `useMemo`, `useCallback` and custom hooks; learn when not to use them.
- Forms, controlled inputs, validation and reusable components.
- Routing, layouts, loading/error states and API integration.
- State management: start with React state and Context; add a library only when complexity warrants it.
- Data fetching, caching and server state; understand a tool such as TanStack Query.
- Component testing with React Testing Library and user-centred tests.
- Accessibility, responsive design and basic performance profiling.

**Build:** a React + TypeScript dashboard with search, filters, pagination, forms and API integration.

**Exit check:** build a responsive React screen that consumes an API and handles success, validation, loading and failure states.

### Phase 4 — Backend engineering with FastAPI

#### A. Backend fundamentals

- Request lifecycle, routing, middleware and dependency injection.
- REST resource design, HTTP methods, status codes and headers.
- Path parameters, query parameters, request bodies and response models.
- Validation, serialisation and consistent error responses.
- Pagination, filtering, sorting and search.
- API versioning, OpenAPI documentation and backward compatibility.

#### B. FastAPI

- Application setup, routers and modular project layout.
- Pydantic models for request and response validation.
- Dependency injection for database sessions, settings and authentication.
- Sync vs async endpoints; do not call blocking work directly inside async handlers.
- Middleware, CORS, exception handlers and lifespan events.
- File uploads, static files and WebSocket fundamentals when required.
- Configuration through environment variables and typed settings.
- API documentation via `/docs` and `/openapi.json`.

#### C. Professional backend structure

A maintainable starting structure might look like:

```text
backend/
├── app/
│   ├── main.py
│   ├── api/
│   │   └── routers/
│   ├── core/          # configuration, security, logging
│   ├── models/        # database models
│   ├── schemas/       # Pydantic request/response models
│   ├── services/      # business logic
│   ├── repositories/ # data access (where useful)
│   └── db/            # session and database setup
├── tests/
├── alembic/
├── pyproject.toml
└── .env.example
```

Do not add layers just to look enterprise-ready. Introduce a service or repository layer when it clarifies responsibilities or makes testing easier.

**Build:** a task or student management REST API with CRUD, validation, filtering, pagination and OpenAPI documentation.

**Exit check:** explain the path from an incoming request through validation and business logic to a database query and response.

### Phase 5 — Databases and data access

#### A. SQL and PostgreSQL

- Tables, rows, columns, data types and primary/foreign keys.
- `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `WHERE`, `ORDER BY`, `GROUP BY` and joins.
- Constraints, unique indexes, nullability and referential integrity.
- One-to-one, one-to-many and many-to-many relationships.
- Transactions and ACID properties; commit and rollback.
- Indexes and query plans (`EXPLAIN`); avoid adding indexes blindly.
- Aggregates, subqueries, CTEs and window functions.
- Normalisation basics and practical denormalisation trade-offs.
- Backups, restore concepts and connection pooling.

#### B. SQLAlchemy and migrations

- SQLAlchemy 2.x ORM and Core concepts.
- Models, sessions, transactions and relationship loading.
- Prevent N+1 query patterns; understand eager/lazy loading.
- Parameterised queries and safe handling of user input.
- Alembic migrations: create, review, apply and roll back migrations.
- Test database setup and isolated test data.

**Build:** convert the task API from in-memory data to PostgreSQL; add users, projects and tasks with relationships and migrations.

**Exit check:** write joins and aggregations directly in SQL, explain an index, and safely migrate a changed schema.

### Phase 6 — Testing, quality and debugging

- Unit tests for pure functions and business rules.
- API/integration tests with pytest and HTTPX.
- Test fixtures, parametrisation, dependency overrides and test database isolation.
- Frontend tests with React Testing Library.
- End-to-end browser tests with Playwright for critical flows.
- Mock external services at boundaries; avoid mocking every internal detail.
- Test happy paths, validation failures, permissions, edge cases and regressions.
- Code formatting/linting with Ruff; use type checking where useful.
- Debugging with logs, breakpoints and reproducible failing cases.
- Coverage is a signal, not the goal; prioritise meaningful tests.

**Build:** a test suite for registration, login, CRUD, role permissions and key frontend flows. Run it with one documented command.

**Exit check:** demonstrate that a bug is caught by a regression test before the fix and passes after it.

### Phase 7 — Security and production readiness

Learn security as part of every feature, not as a final checklist.

- Password hashing with a modern password-hashing library; never store plaintext passwords.
- Authentication vs authorisation; role- and resource-level permissions.
- Secure session or token handling; JWT claims, expiry, rotation and revocation trade-offs.
- OAuth 2.0 / OpenID Connect concepts and third-party login integration.
- Input validation, output encoding and parameterised database access.
- CORS is not authentication; configure explicit trusted origins.
- CSRF concepts for cookie-authenticated browser applications.
- XSS, SQL injection, SSRF, insecure direct object references and file-upload risks.
- HTTPS, secure cookies, security headers and rate limiting.
- Secrets management; keep `.env` out of Git and provide `.env.example` without secrets.
- Dependency vulnerability review, least privilege and safe error messages.
- Backups, privacy-aware logging and data-retention basics.

**Build:** secure the task application with registration, login, protected routes and per-user authorisation. Test that one user cannot access another user's private records.

**Exit check:** explain authentication vs authorisation and demonstrate at least one permission test.

### Phase 8 — Deployment, containers and CI/CD

#### A. Linux and deployment basics

- Linux shell, permissions, processes, ports and environment variables.
- DNS, domains, TLS certificates, reverse proxies and HTTPS.
- Production server configuration and process management.
- Static asset hosting and frontend/backend origin configuration.

#### B. Docker

- Images, containers, layers, volumes, networks and registries.
- Write a Dockerfile for the API; use a non-root user and production dependencies.
- Use Docker Compose for API + PostgreSQL and optional Redis.
- Health checks, persistent data volumes and environment configuration.
- Never bake secrets into images.

#### C. CI/CD

- GitHub Actions workflow triggers, jobs, steps, artifacts and secrets.
- Run lint, type checks and tests on pull requests.
- Build frontend and backend; build and scan container images where practical.
- Deploy only after checks pass; use separate staging and production configuration.
- Database migrations must be an intentional release step, not an unreviewed side effect.
- Add rollback and recovery notes.

#### D. Choose one cloud path

Pick **one** to start: AWS, Azure, Google Cloud, or a simpler managed application platform. Learn the concepts that transfer across providers:

- Compute/service hosting, managed PostgreSQL and object storage.
- IAM/roles, networking, firewall rules and secret stores.
- Logs, metrics, health checks, cost controls and backups.
- Deployment environments, domains and TLS.

**Build:** containerise and deploy the full-stack application. Add a CI workflow that runs tests and a documented deployment process.

**Exit check:** share a working HTTPS URL, describe the architecture, and explain how you would recover from a failed release.

### Phase 9 — Advanced backend and system design

Learn these after a reliable monolithic application is deployed.

- Caching: Redis, cache-aside, TTL, invalidation and cache stampede basics.
- Background jobs: Celery or Dramatiq with Redis/RabbitMQ; retries, idempotency and dead-letter handling concepts.
- Scheduled work and long-running task status.
- File/object storage and signed upload/download URLs.
- WebSockets and Server-Sent Events for real-time updates.
- Search: PostgreSQL full-text search first; dedicated search engines only when needed.
- API throttling, connection pooling and query optimisation.
- Monolith vs modular monolith vs microservices; service boundaries and distributed-system costs.
- Message queues, eventual consistency, idempotency and at-least-once delivery.
- System design: requirements, capacity estimates, API/data design, failure modes and trade-offs.

**Build:** add a background report-generation or notification workflow with retries, task status and observability.

**Exit check:** justify when a background queue or cache is needed and describe its failure modes.

### Phase 10 — AI-enabled application development

AI integration is an optional specialisation, not a substitute for full-stack fundamentals.

- Call a hosted model API securely from the backend; keep provider keys server-side.
- Understand prompts, context windows, tokens, latency and cost.
- Structured outputs and schema validation.
- Embeddings and semantic search; retrieval-augmented generation (RAG) concepts.
- Document ingestion, chunking, metadata and access control for retrieved content.
- Evaluate answer quality, retrieval quality, latency and cost with representative test cases.
- Guard against prompt injection, data leakage and unsafe tool execution.
- Use human review for high-impact decisions; provide clear failure and fallback paths.
- Treat model output as untrusted input and validate it before taking actions.

**Build:** add a support assistant or document-search feature to an existing product. Include citations to retrieved documents, evaluation examples, usage limits and a non-AI fallback.

**Exit check:** explain how you evaluate quality and prevent an AI response from bypassing application permissions.

### Phase 11 — Portfolio, interviews and job readiness

- Make 2–3 projects complete rather than publishing many unfinished tutorials.
- Each repository should have a clear README, features, architecture diagram, setup steps, `.env.example`, tests, screenshots and live demo where possible.
- Use meaningful commits, issues, branches and pull requests.
- Prepare to explain design decisions, failures, trade-offs and what you would improve.
- Practise Python, SQL, JavaScript/TypeScript, REST, database design and basic DSA.
- Review authentication, testing, Docker, deployment and debugging scenarios.
- Write concise project stories: problem, users, architecture, your contribution, engineering decisions and measurable result.
- Tailor your resume to the role; never claim tools or production experience you cannot explain.

---

## 5. Django and Flask: when to learn them

The main learning path uses **FastAPI + React + TypeScript** to build a decoupled API-driven application. Django and Flask are valuable, but they solve somewhat different needs.

| Framework | Strengths | Good fit | Learning advice |
|---|---|---|---|
| Django | Batteries-included framework, ORM, admin, auth, templates | Content-heavy products, admin systems, conventional business applications | Learn after core Python and one deployed API; add Django REST Framework if API work is required |
| FastAPI | Type hints, Pydantic validation, OpenAPI, async support | API-first services, integrations, AI/ML model APIs | Recommended primary backend for this roadmap |
| Flask | Small core and flexible extensions | Small services, lightweight apps, understanding framework composition | Learn when a project or role calls for it; not necessary to learn alongside FastAPI |

Also understand the server interfaces at a high level:

- **ASGI** supports asynchronous Python applications and protocols such as WebSockets. Uvicorn is a common ASGI server.
- **WSGI** is the traditional synchronous Python web-server interface. Gunicorn is commonly used with WSGI applications and can also manage ASGI workers when configured appropriately.
- Do not assume every deployment needs Nginx, Gunicorn, Kubernetes or microservices. Use the hosting platform's supported production serving model and add components only for a concrete reason.

---

## 6. Portfolio projects

Build projects in increasing complexity. A project is complete only when it has meaningful validation, tests, documentation and a reproducible run/deploy process.

### Project 1 — Personal portfolio and contact form

**Stack:** HTML, CSS, TypeScript/JavaScript, React; optional FastAPI contact endpoint.

**Features:** responsive design, accessible navigation, project cards, contact form, validation, clear error/success states and deployment.

**Demonstrates:** frontend fundamentals and presentation of your work.

### Project 2 — Task / Student Management System

**Stack:** React + TypeScript, FastAPI, PostgreSQL, SQLAlchemy, Alembic, pytest.

**Features:** registration/login, CRUD, search, filtering, pagination, role-based permissions, form validation, tests and API docs.

**Demonstrates:** the core full-stack workflow and relational data modelling.

### Project 3 — Event Booking or E-commerce Application

**Stack:** React + TypeScript, FastAPI, PostgreSQL, Docker, CI/CD.

**Features:** catalogue/events, availability, booking/cart, order status, cancellation rules, admin views, transaction-safe updates, audit history and deployment.

**Engineering challenges:** race conditions, database transactions, authorisation, validation, payment-provider sandbox integration and idempotent webhooks. Never store raw card details.

**Demonstrates:** realistic business logic and production-minded engineering.

### Project 4 — Document Assistant (optional AI project)

**Stack:** React, FastAPI, PostgreSQL with a vector extension or a managed vector store, model API.

**Features:** private document upload, parsing, retrieval, answer citations, per-user access controls, rate limits, quality evaluation and feedback.

**Demonstrates:** safe AI integration into a normal full-stack product.

### Project quality checklist

- [ ] Clear problem statement and intended users
- [ ] Architecture diagram and data model
- [ ] Responsive, accessible frontend
- [ ] Validated API with useful status codes
- [ ] Database migrations and sensible constraints
- [ ] Authentication and resource-level authorisation where needed
- [ ] Unit and integration tests
- [ ] No secrets committed; `.env.example` included
- [ ] Lint/type checks and CI workflow
- [ ] Docker or reproducible local setup
- [ ] Live HTTPS demo or clear local run instructions
- [ ] Screenshots, known limitations and future improvements

---

## 7. Suggested weekly study routine

A sustainable 10–15 hour week could look like this:

| Activity | Hours / week | How to use it |
|---|---:|---|
| Learn concepts and read docs | 3 | Focus on one topic at a time |
| Build the current project | 5–7 | Spend more time coding than watching |
| Exercises and debugging | 1–2 | Reproduce and fix errors yourself |
| Review and notes | 1 | Summarise what you can explain |
| GitHub and interview practice | 1–2 | Commit work and explain decisions |

**Suggested ratio:** roughly 30% learning, 60% building and 10% review. Adjust it to your current level. Avoid collecting courses without shipping projects.

---

## 8. Job-ready skill checklist

### Programming and tools
- [ ] I can write modular Python with type hints and handle errors.
- [ ] I can use Git branches, commits and pull requests.
- [ ] I can read logs, debug failures and use a terminal.

### Frontend
- [ ] I can build a responsive React + TypeScript interface.
- [ ] I can handle forms, API requests and loading/error states.
- [ ] I understand accessibility and basic browser debugging.

### Backend and data
- [ ] I can design REST endpoints and validate inputs.
- [ ] I can build a FastAPI application with clear separation of concerns.
- [ ] I can design PostgreSQL tables and write joins and transactions.
- [ ] I can use SQLAlchemy and maintain Alembic migrations.

### Quality and security
- [ ] I can write meaningful tests with pytest and HTTPX.
- [ ] I understand authentication, authorisation and common web risks.
- [ ] I can manage secrets and configure CORS safely.

### Delivery
- [ ] I can run the application with Docker/Compose.
- [ ] I can configure CI checks and deploy an HTTPS application.
- [ ] I can read logs and explain how to troubleshoot a production issue.

### Portfolio and communication
- [ ] I have at least two complete, documented projects.
- [ ] I can explain architecture, trade-offs and my own contribution.
- [ ] I can solve basic Python, SQL and data-structure problems.

You do not need to tick every advanced item before applying. Prioritise the requirements in the job descriptions you are targeting and be honest about your depth.

---

## 9. Common mistakes to avoid

1. **Learning too many frameworks together:** choose FastAPI first; compare Django and Flask later.
2. **Skipping JavaScript and TypeScript:** Python alone does not build a modern React frontend.
3. **Using an ORM without learning SQL:** understand joins, indexes and transactions yourself.
4. **Building only tutorial clones:** change requirements and make independent design decisions.
5. **Skipping tests and security:** add them while building features, not after the application is finished.
6. **Premature microservices/Kubernetes:** a well-structured monolith is a better first production system.
7. **Hardcoding secrets:** use environment variables and a secret store; rotate any key that is exposed.
8. **Treating AI output as trusted:** validate generated content, permissions and tool actions.
9. **Chasing versions by memory:** use supported versions and official release/documentation pages when starting a project.
10. **Assuming a roadmap guarantees a job:** hiring varies by location, experience, company and role. Projects, communication and interview performance matter too.

---

## 10. Official learning resources

Prefer official documentation for current syntax, supported versions and security guidance. Some documentation changes over time; check the version you are using.

### Core development

- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Python Packaging User Guide](https://packaging.python.org/)
- [Git Book](https://git-scm.com/book/en/v2)
- [GitHub Skills](https://skills.github.com/)
- [MDN Web Docs](https://developer.mozilla.org/)

### Frontend

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [React Learn](https://react.dev/learn)
- [Vite Guide](https://vite.dev/guide/)
- [Web Accessibility Initiative (WAI)](https://www.w3.org/WAI/)

### Backend and data

- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Pydantic Documentation](https://docs.pydantic.dev/latest/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [SQLAlchemy 2.x Documentation](https://docs.sqlalchemy.org/en/20/)
- [Alembic Documentation](https://alembic.sqlalchemy.org/)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)

### Testing, security and delivery

- [pytest Documentation](https://docs.pytest.org/)
- [HTTPX Documentation](https://www.python-httpx.org/)
- [Playwright Documentation](https://playwright.dev/docs/intro)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Docker Get Started](https://docs.docker.com/get-started/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [AWS Skill Builder](https://skillbuilder.aws/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)

### Industry context

- [Stack Overflow Developer Survey](https://survey.stackoverflow.co/)
- [GitHub Octoverse](https://github.blog/news-insights/octoverse/)

---

## 11. How to use this roadmap

1. Start at your weakest relevant phase; do not repeat topics you can already demonstrate.
2. For each phase, read the concepts, build the deliverable and complete the exit check.
3. Keep notes and code in separate, focused GitHub repositories or folders.
4. Revisit official documentation when versions or APIs change.
5. Update this roadmap as your goals and target job descriptions change.

**Definition of done:** you can independently design, implement, test, secure, deploy and explain a full-stack application—not merely recognise the names of its tools.

---

## Research and roadmap methodology

This roadmap is a curated learning recommendation, not a statistically complete survey of all employers. It combines foundational web engineering skills, current official documentation and broad ecosystem signals. For example, the 2026 Stack Overflow Developer Survey reports substantial usage of JavaScript, SQL, HTML/CSS, Python and TypeScript, with React and FastAPI represented in framework usage; GitHub's Octoverse tracks strong Python and TypeScript communities. These data points indicate ecosystem activity, not guaranteed hiring demand for a particular candidate or city.

When tailoring this roadmap to a specific role, analyse recent job descriptions in the target location and distinguish **required** skills from **preferred** skills. Prioritise the recurring requirements and build evidence through projects.

---

*Last reviewed: December 2026. Check official documentation for the latest supported versions before installing dependencies.*
