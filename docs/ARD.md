# NodeSlide | Agent Requirement Document (ARD)

**Status:** Code-backed requirements and architecture review, 2026-12-09. Baseline source: [`e0b35c93`](https://github.com/HomenShum/NodeSlide/tree/e0b35c930a42603f4a2f67fbc0ec42298cfe4ae6). Existing evidence is not a fresh test, release approval, or production health assertion. Proposed controls are explicitly marked.

## 1. Problem, value and current user workflow
Authors of diligence and decision decks need editable slides whose numbers and revisions remain defensible. Manual baseline: collect brief and source data → synthesize the story → edit slide objects → inspect source claims and version → export and reopen. Measure elapsed time per approved deck, human correction minutes, wrong or unsupported claims, and editable export success. Current representative manual figures are not recorded here.

## 2. Scope, architecture and controls
A person submits a brief (and optional data), creates or opens a deck, or asks for a scoped edit. The hosted create path checks admission and creates the StorySpec, plans primitives and materializes typed deck state. The deterministic model route is the no-provider comparison; CLI/MCP share the same governed contracts and must not become an alternative mutation authority. Browser, HTML and PPTX are derived, not canonical. Non-goals: autonomous publication, arbitrary source ingestion, pixel-only slides as an editable deck.

```mermaid
flowchart LR
 A[Author or approved CLI and MCP] --> B[Scope and admission]
 B --> C[StorySpec and typed model plan]
 C --> D[Deterministic materializer]
 D --> E[Canonical DeckSnapshot]
 E --> F[Editor and evidence inspector]
 E --> G[Browser HTML and editable PowerPoint]
```

### Authority, errors and evidence
Planner returns operations, not arbitrary writes. A proposal binds scope, base version, and digest. The server validates operations and checks the deck's version before commit; human review is distinct from a narrow automated validation pass. A stale, cancelled, malformed, out-of-scope or tampered operation must never overwrite the working deck. Canonical private data and provider keys are not public-publish outputs. Read [governed CLI/MCP contract](EXTERNAL_AGENT_ACCESS.md) before accepting any alternate route.

```mermaid
sequenceDiagram
 participant U as Author
 participant A as Agent
 participant V as Server validation
 participant D as Canonical deck
 U->>A: Request scoped edit
 A->>V: Operations and expected version
 alt Scope valid and author accepts current proposal
 V->>D: Compare version and commit
 D-->>U: New version and receipt
 else Rejected, cancelled or stale
 V-->>U: Explain failure and keep the working deck
 end
```

## 3. Evaluation and go-live gate
- Existing surfaces: [walkthrough](START_HERE.md), [product handoff](../HANDOFF.md), [scripts and gates](../package.json), README's dated production recording. The handoff shows a synthetic multiline CSV chart was exported with native values 100/120/140. It does not prove arbitrary charts, arbitrary data, current model performance, or a current deployment.
- Proposed paired acceptance: compare manual and assisted on the same brief/data; sample composition, claim-to-source alignment, unauthorized writes, stale versions, cancel/retry, rerender and persistence. Require zero unauthorized/stale writes on critical fixtures, explicit failure when coverage is missing, and independent reopen of PPTX with native editable element types and matching values. Record exact commit, model/route or deterministic mode, fixture, elapsed, and cost per accepted deck; set latency and quality targets before shadow.
- Proposed launch: keyless fixtures first; then opt-in scoped users on read-only/traceable shadow proposals against the manual baseline; then enable any wider use only with owner sign-off. Retain the last verified deployment, disable affected edit path on data or authority failure, and keep human edit/export available if safe. Suggested owners: product workflow reviewer, runtime/Convex maintainer, release and QA reviewer; named accountability and on-call unverified. Risks: unsupported claims dressed as language quality, stale proposals, schema drift and lossy export.

Method: [Anthropic FDE workflow](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents). Revisit this ARD when input or write authority, artifact format, evaluation gates, or rollout policy change.
