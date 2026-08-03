# FL-01: AI Workflow Audit & Tool Setup Deliverable

**Course Track:** General AI Fluency  
**Student/Intern Profile:** Software Engineering & AI Intern  
**Framework Reference:** *On-boarding your AI Intern* (Ethan Mollick) & *AI Fluency: Framework & Foundations* (Anthropic Academy)  

---

## Part 1: Weekly Workflow Audit Table (1 to 2 Pages)

The following table audits 14 recurring tasks from a real weekly schedule across software engineering work, technical study, and side projects. Tasks are classified into Ethan Mollick's four AI delegation operational modes:
- **Just Me**: High-trust, empathetic, or security-sensitive human-only tasks.
- **Delegate to AI with Review**: AI drafts/synthesizes; human verifies and approves.
- **Collaborate with AI**: Human-AI co-creation and interactive sparring.
- **Fully Automate**: Rule-based, deterministic pipeline scripts.

| Task # | Recurring Weekly Task | Context | Classification | One-Line Rationale |
| :---: | :--- | :--- | :--- | :--- |
| **01** | **Live Daily Standup & Mentor Sync** | Interpersonal / Work | **Just Me** | Requires real-time human empathy, personal status accountability, and spontaneous communication AI cannot replicate. |
| **02** | **Production Code Review Sign-off & Merging** | Security / Work | **Just Me** | Final accountability for system security, production safety, and architecture integrity rests strictly on human sign-off. |
| **03** | **Handling API Credentials & Secret Management** | DevOps / Security | **Just Me** | Security compliance prohibits sharing production keys, tokens, or environment credentials with external LLMs. |
| **04** | **Writing Boilerplate Unit & Integration Tests** | Software Dev | **Delegate to AI with Review** | AI generates unit test stubs quickly, but human review is mandatory to verify edge cases and mock assertions. |
| **05** | **Drafting Technical Documentation & API Docs** | Software Dev | **Delegate to AI with Review** | AI synthesizes code comments into structured Markdown fast, requiring a human skim for zero hallucinated methods. |
| **06** | **Initial Bug Investigation & Stack Trace Parsing** | Debugging / Ops | **Delegate to AI with Review** | AI excels at highlighting stack trace root causes and line ranges, though fixes require human runtime verification. |
| **07** | **Refactoring Legacy Code Modules** | Software Dev | **Collaborate with AI** | Best solved iteratively: AI suggests modular design patterns while the developer guards domain logic context. |
| **08** | **System Architecture & Data Model Design** | Engineering Design | **Collaborate with AI** | Sparring with AI reveals schema trade-offs and failure modes while the engineer defines business requirements. |
| **09** | **Learning New Frameworks & API Exploration** | Technical Study | **Collaborate with AI** | Using AI as an interactive tutor allows rapid concept Q&A, customized code examples, and instant syntax clarification. |
| **10** | **Brainstorming Feature Ideas & UI Concepts** | Side Project | **Collaborate with AI** | AI provides wide divergent concept variants, which the developer filters for technical feasibility and UX quality. |
| **11** | **Code Formatting & Style Linting** | Quality / DevOps | **Fully Automate** | Deterministic tools like Prettier, ESLint, and Black enforce style rules flawlessly without needing LLM reasoning. |
| **12** | **Generating Release Notes & Changelogs** | Work / Operations | **Fully Automate** | Git commit logs can be parsed into Markdown release notes automatically via standard script/GitHub Action triggers. |
| **13** | **Synthesizing Weekly Research Papers & Articles** | Study / Research | **Delegate to AI with Review** | AI summarizes dense technical PDFs efficiently, but human reading is required for deep conceptual takeaways. |
| **14** | **Drafting Routine Status Emails & PR Summaries** | Work / Comms | **Delegate to AI with Review** | AI converts raw commit logs and bullet points into professional PR summaries that require quick human verification before posting. |

---

## Part 2: Configured Custom Instructions (Claude & Free Tier Toolkit)

> [!NOTE]
> **Free Toolkit & Zero-Cost Compatibility**: If the Claude Projects feature requires a paid subscription on your account, the custom instructions template below is fully compatible with **Claude Free Custom Instructions** or **ChatGPT Free Custom Instructions** (`Settings -> Custom Instructions`).

### Custom Instructions Prompt Template

Configure the following prompt under **Custom Instructions / System Prompt**:

```markdown
# Role & Identity
You are assisting a Software Engineering & AI Intern working on full-stack web applications (TypeScript, React, Next.js, Python) and autonomous AI agent architectures.

# Tone & Style Preferences
- Direct & Technical: Get straight to the solution without conversational filler, pleasantries, or preamble.
- Structured Output: Format explanations using clean GitHub-flavored Markdown, bullet points, and code snippets.
- Code Standards: Provide production-ready, typed code with edge-case handling and inline comments explaining non-obvious choices.
- No Assumptions: If project context or requirements are ambiguous, list specific questions instead of guessing.

# Current Objectives & Focus
1. AI Fluency Execution: Mastering AI collaboration, delegation, and workflow automation across assignments FL-01 through FL-04.
2. Automated Testing & Refactoring: Building modular, fully-tested codebase architectures.
3. Agentic System Engineering: Designing robust agent workflows and developer tooling.
```

### Configured Custom Instructions Screenshot Evidence

![Custom Instructions Configuration Screenshot](./assets/screenshots/claude_project_setup.png)  
*(Configured Custom Instructions showing saved identity, tone preferences, and goals in Claude/ChatGPT free toolkit UI)*

---

## Part 3: Three Target Tasks & "Done Well" Success Definitions

The three audit tasks selected to carry forward and optimize in **FL-02**, **FL-03**, and **FL-04** are defined below with measurable success criteria:

### Target Task 1 (FL-02 Target): Automated Test Suite & Edge-Case Generation
- **Origin**: Audit Task #04 (*Delegate to AI with Review*)
- **Quantitative Metrics**:
  - Achieves **≥ 85% branch coverage** and **≥ 90% statement coverage** on target modules.
  - **100% test pass rate** on initial execution after human review.
  - Reduces test generation time by **≥ 60%** (<15 mins/file).
- **Qualitative Metrics**:
  - Covers boundary conditions (`null`, `undefined`, empty arrays, network timeouts).
  - Strict adherence to the **Arrange-Act-Assert (AAA)** pattern with clean mocks.

---

### Target Task 2 (FL-03 Target): Codebase Refactoring & Architecture Sparring
- **Origin**: Audit Task #07 (*Collaborate with AI*)
- **Quantitative Metrics**:
  - Reduces cyclomatic complexity by **≥ 30%** and line redundancy by **≥ 20%**.
  - **0 breaking API changes** and **0 regression test failures**.
  - **0 `any` types** introduced (100% strict TypeScript compliance).
- **Qualitative Metrics**:
  - Enforces clean separation of concerns (UI decoupled from business logic).
  - Self-documenting function names and modular files (<200 lines/file).

---

### Target Task 3 (FL-04 Target): Technical Documentation & Release Notes Automation
- **Origin**: Audit Tasks #05 & #12 (*Delegate / Automate*)
- **Quantitative Metrics**:
  - **100% of public functions, props, and return types** documented with zero missing descriptions.
  - **0 hallucinated parameters**, non-existent endpoints, or incorrect type annotations.
  - Written in **<20 minutes** per release cycle.
- **Qualitative Metrics**:
  - Technical prose is clear, concise, and structured for new intern onboarding.
  - Includes copy-paste runnable usage code examples for every exported module.

---

## Part 4: Free Toolkit Account & Course Enrollment Summary

| Setup Item | Platform | Tier | Status | Evidence Location |
| :--- | :--- | :--- | :---: | :--- |
| **Claude Free Account** | Claude.ai | Free | ✅ Active | Free tier workspace |
| **ChatGPT Free Account** | OpenAI | Free | ✅ Active | Initialized for multi-model comparison |
| **Anthropic Academy** | Anthropic | Free | ✅ Enrolled | Module 1 Completed |
| **Custom Instructions** | Claude / ChatGPT | Free / Pro | ✅ Configured | Part 2 above & `claude_project_setup.md` |
