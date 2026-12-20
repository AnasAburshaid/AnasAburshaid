# Anas Aburshaid

**Backend software engineer** | C# / ASP.NET Core and Python / FastAPI | Amman, Jordan

I build backend systems and the AI features that sit on top of them. My two main projects are a deployed multi-warehouse inventory platform with a tool-calling AI assistant (Stockly) and an AI learning platform with a mentor agent (Masar). In both, the AI can only propose actions. A human approves them before anything is written.

[Email](mailto:anasaburshaid@gmail.com) | [LinkedIn](https://www.linkedin.com/in/anas-aburshaid-950192367/)

Open to junior backend roles: .NET, Python/FastAPI, and AI application engineering.

---

## Selected Work

### Stockly: multi-warehouse inventory platform

[Repository](https://github.com/AnasAburshaid/Stockly) | [Live demo](https://lively-rock-0fea8bc10.6.azurestaticapps.net)

Handles inventory, procurement, and sales across multiple warehouses. The core problem was keeping stock correct under concurrent writes, so stock is never stored as a mutable number.

- **Append-only stock ledger.** Stock on hand is derived from ledger entries, and writes are serialized with SQL Server application locks.
- **Idempotent workflows.** Purchase receiving and sales fulfillment can be retried safely without double-counting stock.
- **Warehouse-scoped authorization.** Users only see and change data for warehouses they are assigned to.
- **AI assistant with 11 server-side tools** (OpenRouter). It can draft purchase and sales order proposals, but a user must approve each one before it is created.
- **Shipped, not just built.** Containerized with Docker, deployed on Azure, with CI through GitHub Actions.

`C#` `ASP.NET Core 8` `Entity Framework Core` `SQL Server` `React` `TypeScript` `Docker` `Azure`

### Masar: AI-powered learning platform

[Repository](https://github.com/AnasAburshaid/masar)

Helps developers plan learning roadmaps, track progress, and work with an AI mentor that knows their context.

- **Clean Architecture** with separate domain, application, infrastructure, and presentation layers.
- **AI mentor** with tool calling and conversation context management. Actions that change user data go through human-in-the-loop approval.
- **Document-grounded roadmap generation** from the learner's own material.
- **Adaptive review** using FSRS-based spaced repetition, with AI-generated assessments.
- JWT authentication with per-user data isolation.

`Python` `FastAPI` `SQLAlchemy` `PostgreSQL` `Next.js` `TypeScript` `Tailwind CSS`

### DVLD: driving license management system

A desktop application that models the workflows of a driving license department: issuance, renewal, replacement, detention, release, and the full test and appointment cycle.

- 14-table relational SQL Server schema with validation rules and fee tracking.
- 3-tier architecture separating presentation, business logic, and data access.

`C#` `.NET` `Windows Forms` `ADO.NET` `SQL Server`

### Smart Integrated University System: graduation project

A university management platform built by a team of three. I owned the backend.

- 10+ documented REST endpoints with role-based workflows for students, instructors, and administrators.
- Course registration with capacity validation, GPA calculation, grading, attendance, and transcripts.
- Course recommendation logic based on prerequisites, seat capacity, and credit-hour limits.

`C++` `Drogon` `SQLite` `React` `TypeScript`

---

## Experience

**Software Engineering Trainee, Adaptive Tech Soft (ATS)** | Oct 2026 - Dec 2026
Built web application features in Java with JSF and PrimeFaces. Implemented backing beans, a DAO layer, and Oracle CRUD operations through JDBC prepared statements.

**Software Engineering Intern, Adaptive Tech Soft (ATS)** | Mar 2026 - Jun 2026
Three-month corporate internship. Worked on Oracle SQL: data retrieval, filtering, joins, and database operations.

---

## Core Stack

| Area | Tools |
| :--- | :--- |
| Languages | C#, Python, TypeScript, SQL, Java, C++ |
| Backend | ASP.NET Core, FastAPI, Entity Framework Core, SQLAlchemy, REST APIs |
| Data | SQL Server, PostgreSQL, SQLite, Oracle |
| AI | LLM integration, tool calling, structured outputs, human-in-the-loop design |
| Delivery | Docker, Azure, GitHub Actions, Git, xUnit |

---

## Currently Building and Learning

- Advanced ASP.NET Core and EF Core, with a focus on authentication, authorization, and testing
- Retrieval-Augmented Generation (RAG) and vector search for production AI features

---

## Education

**B.Sc. Software Engineering**, Al-Balqa Applied University | 2022 - 2026
