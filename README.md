<p align="center">
  <img src="assets/banner.svg" alt="AgentMesh — permissions, approvals and audit logs for AI agents" width="100%">
</p>

<p align="center">
  <strong>Permissions, human approvals, and tamper-evident audit logs for AI agents.</strong><br>
  Zero dependencies. Local-first. Fail-closed by default.
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-ff2a1a?style=flat-square">
  <img alt="Node 18+" src="https://img.shields.io/badge/node-%E2%89%A518-ffb020?style=flat-square">
  <img alt="Zero dependencies" src="https://img.shields.io/badge/dependencies-0-111111?style=flat-square">
  <img alt="Tests: 12 passing" src="https://img.shields.io/badge/tests-12%20passing-111111?style=flat-square">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#api">API</a> ·
  <a href="#status--honest-limitations">Limitations</a> ·
  <a href="https://moonlit-babka-111574.netlify.app">Live demo</a>
</p>

| 🛡 Policy | 👥 Approvals | ⛓ Audit |
| :--- | :--- | :--- |
| Allow / deny / require approval, deny wins | Named approvers, quorum, expiry | SHA-256 hash chain, verify anytime |

> Your agent can read the docs and pay a $50 invoice on its own.
> A $500 payment waits for two humans. Deleting production is denied outright.
> Every decision lands in a hash-chained audit log you can verify later.

```
$ npx github:BilelAstro/agentmesh demo
docs.read docs:readme        -> executed (Matched rule read-docs (allow))
payment.create amount=50     -> executed (Matched rule small-payments (allow))
payment.create amount=500    -> pending_approval (Payments over 100 need a human)
db.delete prod:users         -> denied (Matched rule no-prod-delete (deny))
after 2 approvals            -> executed

Chain verify: {"ok":true,"entries":10}
```

## Why

Autonomous agents are getting real tools: payments, databases, email, deploys.
Most agent frameworks answer *"can the model call this tool?"* — almost none
answer *"should this agent be allowed to, who approved it, and can we prove
what happened afterwards?"* AgentMesh is that control layer, small enough to
read in one sitting.

## Install

```bash
npm install github:BilelAstro/agentmesh
# or just run the demo, no install:
npx github:BilelAstro/agentmesh demo
```

Requires Node.js 18+. No dependencies, no network calls, no telemetry.

## Quick start

```js
import { AgentMesh } from "agentmesh";

const mesh = new AgentMesh({
  rules: [
    { id: "read-docs",      effect: "allow",            action: "docs.read",      resource: "docs:*" },
    { id: "small-payments", effect: "allow",            action: "payment.create", maxAmount: 100 },
    { id: "big-payments",   effect: "require_approval", action: "payment.create", minAmount: 100 },
    { id: "no-prod-delete", effect: "deny",             action: "*.delete",       resource: "prod:*" },
  ],
  approvalDefaults: { approvers: ["alice", "bob"], quorum: 2 },
});

const result = await mesh.guard(
  { agentId: "billing-agent", role: "billing", action: "payment.create", amount: 500 },
  async () => payInvoice(),          // only runs if allowed / approved
);
// result.status: "executed" | "denied" | "pending_approval"

if (result.status === "pending_approval") {
  mesh.approvals.approve(result.approval.id, "alice");
  mesh.approvals.approve(result.approval.id, "bob");
  await mesh.executeApproved(result.approval.id, async () => payInvoice());
}

console.log(mesh.audit.verify());    // { ok: true, entries: … }
```

## How it works

### 1. Policy engine — fail-closed

Rules match on `action` and `resource` globs (`payment.*`, `prod:*`),
agent `roles`/`agents`, and `minAmount`/`maxAmount` thresholds.

Decision order is deliberately conservative:

1. Any matching **deny** → denied (deny always wins)
2. Else any matching **require_approval** → human approval needed
3. Else any matching **allow** → allowed
4. Nothing matched → **denied** (default deny)

Every verdict carries the matched rule id and a human-readable reason,
so an agent (or a person) can see *why*.

### 2. Approval queue — humans in the loop

- Named approvers only (optional), **quorum** (e.g. 2 of 3), one vote per person
- A single reject closes the request; requests **expire** (default 24 h)
- The executor cannot run until status is `approved`

### 3. Audit log — tamper-evident

Append-only entries, each SHA-256 hash-chained to the previous one.
Edit or delete history and `verify()` fails at the exact sequence number.
Exports to JSONL; verify a file from the CLI:

```bash
npx agentmesh verify-audit audit.jsonl   # {"ok":true,"entries":10}
```

## API

| Export | What it does |
|---|---|
| `new AgentMesh({ rules, approvalDefaults })` | Facade: policy + approvals + audit |
| `mesh.guard(request, executor)` | Evaluate, then execute / deny / queue for approval |
| `mesh.executeApproved(id, executor)` | Run a previously approved request |
| `new PolicyEngine(rules)` / `.evaluate(request)` | Standalone policy decisions |
| `new ApprovalQueue()` / `.create/.approve/.reject/.list` | Standalone approval workflow |
| `new AuditLog()` / `.append/.verify/.toJSONL()` | Standalone hash-chained log |
| `new RateLimiter({ limit, windowMs })` / `.check(key)` | Sliding-window limiter; or `new AgentMesh({ rateLimit })` to gate `guard()` |
| `policy.evaluateAll(requests)` | Dry-run a batch, get allow/deny/approval summary |
| `approvals.cancel/.sweepExpired/.pendingFor(name)` | Withdraw, expire overdue, per-approver inbox |
| `audit.query/.stats/.head`, `verify(entries, { expectedHead })` | Inspect the log; detect truncation vs an anchored head |
| `mesh.stats()` | Rules + approval counts + audit summary |

Rules may also carry `activeHoursUtc: [9, 17]` (UTC window, wraps
midnight) and `contextEquals: { env: "prod" }`. From the shell,
`agentmesh check rules.json request.json` prints the verdict and exits
0 (allow), 3 (needs approval) or 1 (deny) — handy in CI.

A request is `{ agentId, role, action, resource, amount, context }` —
only `action` is required.

## Status & honest limitations

This is an **MVP (v0.2.0)**: the core decision/approval/audit loop works and
is covered by the `node --test` suite, but it is not yet a hosted service. Known gaps:

- State is **in-memory** — persist `audit.toJSONL()` yourself; approval
  persistence adapters are on the roadmap.
- Approver identity is a string you supply — wire it to your real auth
  (SSO, signed webhooks) before trusting it in production.
- The hash chain detects tampering; it does not stop someone with file
  access from rewriting the whole chain. Anchor hashes externally
  (e.g. commit them to git) for stronger guarantees.
- No UI yet — approvals are API/CLI driven.

## Roadmap

- [ ] Persistence adapters (SQLite / Postgres) for approvals + audit
- [ ] Signed approval webhooks (Slack / email / mobile push)
- [ ] Policy-as-code files (YAML) with dry-run simulation against past audit logs
- [ ] Adapters for popular agent frameworks (tool-call middleware)
- [ ] Approval dashboard (self-hosted, single binary)

## Contributing

Issues and PRs welcome — especially real-world policy examples.
See [CONTRIBUTING.md](CONTRIBUTING.md). Run tests with `npm test`.

## License

MIT © Bilel Jammazi — see [LICENSE](LICENSE).

Built by [Bilel Jammazi](https://bileljammazi.cv) — full-stack developer,
3D artist & AI systems engineer. More local-first tools on
[GitHub](https://github.com/BilelAstro).
