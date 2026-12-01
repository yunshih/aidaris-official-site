# AIDARIS Article History

All published articles, newest first.

---

## December 2026 — What Is a Co-worker?

**ZH title:** 同事是什麼？
**Slug:** `what-is-a-coworker`
**Category:** Engineering Philosophy
**Tags:** Co-worker, Human Agent, AI & Work, Engineering Governance, Team Design
**Read time:** 7 min

**Thesis:** In an agentic network, humans are agents too — Human Agents with a specific capability set (authorization, physical action, bearing consequences, trust relationships). The least-designed moment in most AI-integrated teams is when an AI agent reaches its boundary and needs a Human Agent to act in its place. That handoff is where co-worker gets redefined: not "someone who works alongside you," but the node you depend on for what you cannot do — and the node that depends on you.

**Key claims:**
- Three structural relationships in an agentic network: Human × Human (Mission), Human × Agent (Session), Agent → Human Agent (Authorization)
- Mission layer (Human × Human): purpose alignment, shared consequences, accountability — structurally unreplaceable by AI agents
- Session layer (Human × Agent): Human Agent orchestrates AI; the assumption that a Human Agent will appear when AI needs one is almost never explicitly designed
- Authorization layer (Agent → Human Agent): AI needs Human Agents to cross its own boundaries (authorization, physical action, consequence-bearing, trust relationships) — this direction of dependency is the most neglected in team design
- Co-worker redefined: the node you can depend on for what you cannot do, and the node that depends on you — not defined by species but by mutual dependency
- Most AI integration failures are not AI errors; they are absent Human Agents at the handoff point

**Editorial notes:** December 2026 standalone article. Introduces "Human Agent" as explicit named concept. Builds on the AI-work cluster (Nov orchestration, Oct system legibility) but stands alone — no prior articles required. The three-layer structure (Mission / Session / Authorization) provides the spine and is the article's primary contribution to the reader's vocabulary.

---

## November 2026 — The Person Who Uses AI Well Is Not Who You Think

**ZH title:** 能用好 AI 的人，不是你以為的那種人
**Slug:** `who-uses-ai-well`
**Category:** Engineering Philosophy
**Tags:** Orchestration, AI & Work, Engineering Governance, Team Building, Leadership
**Read time:** 7 min

**Thesis:** The two most common criteria organizations use to evaluate AI talent — domain expertise and tool proficiency — are both secondary. Experts have expert blind spots (errors at domain boundaries, tendency to reproduce past selves rather than reach new places); inexperienced adopters lack calibration (can't distinguish "sounds right" from "is right"). The person who actually uses AI well is the orchestrator: someone who maps team capability, routes the right judgment to the right node, and establishes clear accountability at AI-human handoff points.

**Key claims:**
- Expert risk: failure at domain boundaries, not domain center; expertise built when knowledge was scarce may lead them to reproduce past selves via AI rather than explore new territory
- Inexperienced risk: no resistance to AI but no calibration; the appearance is productivity, the underlying gap is judgment
- Orchestration = mapping team capability + routing judgment correctly + establishing accountability at handoffs
- Individual skill frameworks measure secondary things; orchestration cannot be learned quickly
- True scarcity = person asking "who owns this handoff?" — not because they like process, but because they understand how failure accumulates in unaccountable AI-human workflows
- Organizations need to create conditions where orchestration capability can be seen and developed, not just screened for

**Editorial notes:** Fourth article in the AI-work cluster. ZH-first production process. Builds directly on the system legibility argument (Oct 2026) — legibility was the governance gap at code level; this article addresses the equivalent gap at team level. The "third profile" framing (expert / inexperienced / orchestrator) provides the structural spine.

---

## October 2026 — The Code Is Fine. Nobody Understands the System.

**ZH title:** 程式碼夠好了，但沒有人懂這個系統
**Slug:** `system-legibility`
**Category:** Engineering Philosophy
**Tags:** System Legibility, AI & Work, Engineering Governance, Code Quality, Architecture
**Read time:** 7 min

**Thesis:** AI produces code that passes all quality metrics — but "passing review" has never meant "someone understands the system." When output is fivefold, human attention is the bottleneck, and junior engineers disappear, what silently degrades is not code quality but system legibility: the ability of an engineer with no prior context to read, understand, and safely modify the system.

**Grounding:** Anthropic's internal employment research (2026) — 5x code commits, no higher revert rate for agent-written code, 80% of agent session time waiting for human input, junior technical hire share dropping from 27% to 9%.

**Key claims:**
- Quality floor and system legibility are different things; AI maintains the former but is neutral on the latter
- System legibility depends on structural consistency, naming precision, and distributed design intent — none of which appear in CI metrics
- Five locally correct AI decisions do not necessarily add up to one globally comprehensible system
- With attention fixed and output fivefold, review density thins; the depth of understanding per PR decreases
- Junior engineers were the natural pressure test for legibility (forced to ask "why does this work this way?"); their disappearance removes the test, not the problem
- System legibility has no governance equivalent to CI/CD or test coverage — no metric, no gate, no owner

**Editorial notes:** First article grounded in external empirical research (Anthropic employment study). ZH-first production process. Connects to Aug 2026 (cost inversion) and Sep 2026 (wrong solution at speed) as an implicit third chapter on AI speed's hidden costs.

---

## September 2026 — AI Can Build Anything. It Can't Tell You What to Build.

**ZH title:** AI 什麼都能做，但它不知道你該做什麼
**Slug:** `ai-can-build-anything`
**Category:** Engineering Philosophy
**Tags:** Engineering Judgment, AI & Work, Traditional Industry, Digital Transformation
**Read time:** 5 min

**Thesis:** AI makes any technical solution fast to build, which makes "wrong technology choice" the most common and expensive mistake — because judging whether a solution actually solves the business problem comes from shipped experience, not theory, and AI only accelerated theory.

**Running example:** An auto parts distributor (three warehouses, 40k SKUs) rebuilds its inventory system with microservices, real-time sync, and a mobile app — when the real problem was the warehouse posting stock movements at 6 p.m.

**Key claims:**
- Implementation cost was an invisible governance brake; with it gone, technology selection needs deliberate discipline
- Pattern knowledge (how RFID/multi-warehouse sync works) is commoditized; situational knowledge (whether it works *here*) is scarcer
- AI builds the requirement as stated and never questions it — and requirements are usually a symptom dressed as a solution
- Invest in convergence (narrowing to the right solution), not breadth

**Editorial notes:** First article to use a Taiwan traditional-industry scenario throughout. No place names. First article produced ZH-first.

---

## August 2026 — When Code Is Free, What Does Software Engineering Actually Cost?

**Slug:** `when-code-is-free`
**Category:** Engineering Philosophy
**Tags:** Engineering Culture, AI & Work, Professional Identity, ROI
**Read time:** 8 min

**Thesis:** AI has collapsed the marginal cost of writing code. This doesn't make engineering cheaper — it inverts the bottleneck. The cost center moves from execution to judgment: problem definition, output evaluation, feedback loop quality, and architectural integrity. The profession hasn't disappeared; it has shed the automatable parts and kept the parts that require consequence-informed human judgment.

**Key claims:**
- Execution skill is now a commodity; it is no longer sufficient as a professional differentiator
- Building the wrong thing fast is not an improvement — AI makes the wrong thing buildable at unprecedented speed
- Four new cost centers: problem definition, judgment quality, feedback loop speed, architectural integrity
- Four professional capabilities that remain scarce: system intuition, problem framing, risk sensing, value reasoning
- Most organizations are still measuring and hiring for the automatable layer

**CTA:** AIDARIS helps engineering organizations navigate this shift — not just adopting AI tools, but reorienting how engineering judgment is developed, measured, and applied.

---

## July 2026 — Token Budgets Are Engineering Budgets. Treat Them That Way.

**Slug:** `token-budgets-are-engineering-budgets`
**Category:** AI & Engineering
**Tags:** AI Investment, Engineering Governance, Token Budget, ROI
**Read time:** 7 min

**Thesis:** Token spend is not an infrastructure cost — it is an engineering investment. Most teams can't explain what their tokens are buying, which makes it a governance failure, not a cost problem. The fix is mapping token spend to outcomes and treating it with the same discipline as any other engineering budget.

**Key claims:**
- "We spend $X/month on AI" is meaningless without knowing what value it produces
- Token budget decisions are already being made implicitly; the question is whether they're being made deliberately
- Framework: map spend to workflows → attach outcomes → set thresholds → review as a team
- The teams that will get ahead are those that treat token governance as an engineering discipline, not an accounting line

---

## June 2026 — AI Won't Save You. Not Yet.

**Slug:** `ai-wont-save-you-not-yet`
**Category:** AI & Engineering
**Tags:** AI Readiness, Zero-Touch, SRE, Engineering Culture, Architecture
**Read time:** 5 min

**Thesis:** AI amplifies what already exists. Teams without observability, clear ownership, or documented processes don't get saved by AI — they get faster versions of the same failures. Organizational and system maturity are prerequisites, not nice-to-haves.

**Key claims:**
- AI tools are not a substitute for engineering foundations
- The teams getting real value from AI are the ones that already had their house in order
- Specific prerequisites: observability (Layer 0), runbook coverage (Layer 1), SLO governance (Layer 2)
- "Not yet" is not pessimism — it is a roadmap

---

## May 2026 — Who Does What When AI Is on the Team? Rethinking RACI for Human-AI Collaboration

**Slug:** `raci-human-ai-collaboration`
**Category:** AI & Engineering
**Tags:** RACI, Human-AI, Multi-Agent
**Read time:** 8 min

**Thesis:** Traditional RACI breaks down when AI agents are doing work. Clear human-AI accountability requires rethinking who is Responsible, Accountable, Consulted, and Informed when part of the team is not human.

---

## April 2026 — Zero-Touch Architecture Series (Layers 0–4)

Five-part series. Each article covers one layer of the Zero-Touch Operations stack.

| Article | Slug | Layer | Focus |
|---------|------|-------|-------|
| Layer 0: Observability | `zero-touch-layer-0-observability` | Foundation | OpenTelemetry, signal quality |
| Layer 1: Runbook Automation | `zero-touch-layer-1-runbook-automation` | Execution | From documentation to runnable |
| Layer 2: SLOs as Control Loops | `zero-touch-layer-2-slos-control-loops` | Governance | Error budgets, policy automation |
| Layer 3: Immutable Infrastructure | `zero-touch-layer-3-immutable-infrastructure` | Safety | GitOps, self-healing |
| Layer 4: Human Oversight | `zero-touch-layer-4-human-oversight` | Judgment | When and how humans intervene |

**Series thesis:** Zero-Touch is an architecture with five layers, each dependent on the one below. You cannot skip layers. Most teams try to start at Layer 3 or 4 and fail because the foundation isn't there.

---

## March 2026 — The Path to Zero-Touch Operations: An Architecture, Not a Product

**Slug:** `zero-touch-operations-architecture`
**Category:** Engineering Philosophy
**Tags:** Zero-Touch, Observability, Reliability
**Read time:** 7 min

**Thesis:** Zero-Touch Operations is a design philosophy and an architectural commitment, not a vendor category. You build toward it incrementally, layer by layer.

---

## March 2026 — The 10% Engineer: Why AIOps Makes Site Reliability Talent More Critical, Not Less

**Slug:** `ten-percent-engineer-aiops-sre`
**Category:** Engineering Philosophy
**Tags:** SRE, AIOps, Reliability
**Read time:** 6 min

**Thesis:** AIOps handles 90% of operational events automatically. The remaining 10% — the edge cases, novel failures, ambiguous signals — require more sophisticated human judgment, not less. The SRE role becomes rarer and more senior, not obsolete.

---

## February 2026 — The End of the Traditional Software Engineer: The Rise of Human-AI Engineers

**Slug:** `rise-of-human-ai-engineers`
**Category:** AI & Engineering
**Tags:** Human-AI, Future of Work, Team Building
**Read time:** 7 min

**Thesis:** The next generation of engineers are defined by their ability to work with AI systems as collaborators, not just use AI tools. This requires different skills, different hiring criteria, and a different model of what engineering teams look like.

---

## January 2026 — From Factory Floors to AI Pipelines: What Software Can Learn from Manufacturing

**Slug:** `factory-floors-ai-pipelines`
**Category:** AI & Engineering
**Tags:** AI, Engineering Process, Strategy
**Read time:** 6 min

**Thesis:** Manufacturing solved many of the problems that software is now encountering with AI — quality at scale, human-machine collaboration, process discipline under automation. The lessons transfer.

---

## December 2025 — First Principles Thinking in Software Engineering

**Slug:** `first-principles-thinking`
**Category:** Engineering Philosophy
**Tags:** Architecture, Decision Making, Best Practices
**Read time:** 6 min

**Thesis:** Most engineering decisions are made by analogy. First-principles reasoning — breaking problems down to fundamental truths and reasoning up — produces better outcomes and should be the default for consequential decisions.
