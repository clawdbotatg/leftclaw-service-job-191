# ClawdGuard MVP — Scoping Report

**Prepared for:** `0x1d266aae9e1f8cb9228821c40fb5dbc7c771cbce`
**Date:** May 2026
**Engagement:** Always-on DeFi security stress-testing agent, paid exclusively in CLAWD

---

## Executive Summary

ClawdGuard is an always-on DeFi security agent that continuously probes live protocols for compounding, multi-vector attack paths — the class of failure mode that point-in-time audits structurally cannot catch. The motivating event is the **April 2026 KelpDAO/Aave cascade (approximately $292M)**, in which several audited, battle-tested components combined in a way no individual audit had reasoned about. ClawdGuard's thesis is that protocol security must shift from *periodic certification* to *continuous adversarial simulation*.

This report scopes the MVP across five deliverables:

1. **Target protocols** — 8 ranked candidates spanning lending, LRTs, perps, and bridges, all with established audit budgets and onchain treasuries.
2. **CLAWD pricing model** — recommended **hybrid: subscription floor + CV-gated tiers + per-incident burst billing**, with the CV (Coverage-Verified) holding requirement as the primary token-demand driver.
3. **Stress-test definition** — six attack-vector families with concrete DO / MEASURE / PASS-FAIL specs.
4. **Minimum viable integration** — a 5–7 day onboarding flow gated by read-only access, a forked-state simulation sandbox, and a CLAWD escrow.
5. **Competitive landscape** — ClawdGuard is positioned orthogonally to Immunefi (bounties), Sherlock/Code4rena (contests), and Gauntlet/Chaos/Certora (parameter risk + formal verification). The moat is the always-on agent loop, the CLAWD-denominated coverage market, and the data flywheel from cross-protocol simulation.

The recommended MVP scope is **3 launch design partners**, **CV-Bronze through CV-Platinum tiers**, and **5 of the 6 attack vectors live at GA** (bridge exploits deferred to v1.1).

---

## 1. Target Protocols

### 1.1 Selection Criteria

A protocol is a strong ClawdGuard adoption candidate if it meets four criteria simultaneously:

- **Audit culture** — has paid for at least two external audits in the last 24 months.
- **Onchain treasury** — multisig or governance-controlled treasury with sufficient stable assets to fund a CLAWD position.
- **High TVL** — at least $250M, where the cost of a single exploit massively dominates the cost of continuous coverage.
- **Active governance** — recent successful proposals, quorum reliably met, willing to vote on security budget.

### 1.2 Ranked Candidate List

| Rank | Protocol | Category | Approx. TVL (Q1 2026) | Audit History | Governance Activity | Fit Score |
|------|----------|----------|------------------------|----------------|----------------------|-----------|
| 1 | Aave | Money market | ~$22B | OpenZeppelin, Trail of Bits, Certora, SigmaPrime (multi-round) | Very high (Aave DAO, weekly votes) | 9.7 / 10 |
| 2 | Lido | LST | ~$28B | Sigma Prime, MixBytes, StateMind | High (LDO governance, recurring security WG) | 9.4 / 10 |
| 3 | MakerDAO / Sky | CDP / RWA | ~$9B | Runtime Verification, ChainSecurity, Cantina | Very high (executive votes weekly) | 9.3 / 10 |
| 4 | EigenLayer | Restaking | ~$14B | Sigma Prime, Cantina, Spearbit | Medium-high (early DAO maturity) | 9.1 / 10 |
| 5 | GMX | Perps DEX | ~$650M | ABDK, Guardian, Sherlock contest | High (GMX DAO active) | 8.7 / 10 |
| 6 | Pendle | Yield tokenization | ~$5B | Ackee, Spearbit, WatchPug | Medium (vePENDLE governance) | 8.5 / 10 |
| 7 | Across / LayerZero-class bridges | Cross-chain | ~$1–3B | OpenZeppelin, Spearbit | Medium (ACX, treasury active) | 8.2 / 10 |
| 8 | Ethena | Synthetic dollar | ~$5B | Quantstamp, Pashov, Spearbit | Medium (ENA governance forming) | 8.0 / 10 |

### 1.3 Justification by Protocol

- **Aave** — the canonical target. It has the densest set of compounding risk surfaces (oracles, LTV ladders, eMode, GHO, cross-chain Portals) and the strongest precedent for paying for security. The KelpDAO/Aave cascade event directly implicates this surface.
- **Lido** — node-operator slashing, oracle update path, and stETH/wstETH peg are all cross-protocol externality vectors that a continuous agent can monitor in ways an audit cannot.
- **MakerDAO / Sky** — RWA collateral expansion + Spark + Endgame subDAOs create a multi-instance attack surface; treasury depth makes pricing irrelevant.
- **EigenLayer** — AVS proliferation means the attack surface grows weekly. Continuous testing is structurally required, not optional.
- **GMX** — perp DEXs are the highest-skew oracle-manipulation targets; lower TVL but exceptional fit for stress testing.
- **Pendle** — interaction with every major LST/LRT means Pendle inherits everyone else's risk surface.
- **Bridges (Across/LayerZero-secured)** — historically the highest dollar-loss category; high willingness to pay.
- **Ethena** — funding-rate and CEX-dependency edge cases are exactly the multi-vector class ClawdGuard is built for.

### 1.4 Recommended MVP Design Partners

Pick **three** from the top five: one money market (Aave), one LST/LRT (Lido or EigenLayer), and one perp/yield protocol (GMX or Pendle). This gives ClawdGuard a representative test corpus across the three dominant DeFi primitives.

---

## 2. CLAWD Pricing Model

### 2.1 Model Comparison

| Model | Strengths | Weaknesses | Token-Demand Profile |
|-------|-----------|------------|------------------------|
| Per-test | Easy to explain, low buyer commitment | Lumpy revenue, no buy-and-hold pressure on CLAWD, incentivizes minimum usage | Transient flow demand only |
| Subscription | Predictable revenue, aligns with audit-retainer mental model | Doesn't differentiate coverage depth, no holding incentive | Recurring flow demand |
| CV-gated tiers | Creates structural buy-and-hold demand, scales with protocol size, status-good signal | More complex to communicate, requires credible tier differentiation | Persistent stock demand |

### 2.2 Recommended Model — Hybrid

**Primary: CV-gated tiers (stock demand).** Protocols lock CLAWD in an escrow contract to qualify for a coverage tier. Locked CLAWD is non-transferable but redeemable on 30-day notice. This is the buy-and-hold flywheel.

**Secondary: Subscription floor (flow demand).** A small monthly CLAWD payment covers infrastructure cost regardless of tier. This ensures recurring revenue and prevents free-riding by protocols that lock CLAWD but never trigger a test.

**Tertiary: Per-incident burst billing.** When a protocol requests an ad-hoc deep simulation (e.g., before a major parameter change), they pay per test in CLAWD.

### 2.3 Proposed Tier Schedule

| Tier | CLAWD Locked | Monthly Subscription (CLAWD) | Coverage |
|------|---------------|-------------------------------|----------|
| CV-Bronze | 50,000 | 2,500 | Reentrancy + access control, daily scan |
| CV-Silver | 250,000 | 7,500 | + Oracle + flash loan, 4x daily |
| CV-Gold | 1,000,000 | 20,000 | + MEV/sandwich + bridge, hourly, custom invariants |
| CV-Platinum | 5,000,000 | 50,000 | All vectors, continuous (<5 min cadence), dedicated simulation cluster, named human reviewer |

**Per-incident burst:** 5,000 CLAWD per deep simulation run (default chain state fork, 24h compute budget).

### 2.4 Why CV Tiers Drive Real Demand

The CV badge becomes a **credible commitment device**: a protocol that locks 1M CLAWD has more skin in the game than one paying $20k/month in stables. Frontends, aggregators, and risk dashboards can display the CV tier, making it a soft requirement for listing on risk-curated venues (e.g., Morpho-style curated markets, conservative DeFi-native ETFs). This converts CLAWD from a payment token into a **trust-collateral token**, which is the only durable source of token demand.

---

## 3. Technical Definition of a Stress Test

A ClawdGuard "stress test" is a deterministic, reproducible simulation executed against a forked snapshot of mainnet state, optionally extended with an adversarial mempool and synthetic counterparties. Every test is specified by `(DO, MEASURE, PASS/FAIL)`.

### 3.1 Reentrancy Attacks

- **DO:** Fuzz every external entrypoint with a callback-injecting attacker contract. Test single-function reentrancy, cross-function reentrancy, and read-only reentrancy via view-function reads during callback windows.
- **MEASURE:** State invariants (total supply, sum of balances, accounting ledger consistency) before and after the callback chain. Diff storage slots touched during callback vs. expected set.
- **PASS/FAIL:** PASS if all invariants hold across every fuzzed sequence up to depth N=6 and ≥10M random sequences. FAIL on any invariant break, any unexpected storage write during callback, or any value extraction > 0.

### 3.2 Oracle Manipulation

- **DO:** Three sub-tests. (a) Spot-oracle abuse: simulate a single-block swap that moves the reference pool by 5–50% and check downstream pricing. (b) TWAP attack: simulate sustained order flow for the TWAP window and measure realized vs. true mid. (c) Cross-oracle divergence: feed Chainlink, Pyth, and DEX-derived prices with synthetic divergence and check fallback logic.
- **MEASURE:** Maximum extractable value (MEV) per simulated attack, capital required, oracle deviation tolerated before the protocol pauses or reprices.
- **PASS/FAIL:** PASS if extractable value ≤ 0.1% of TVL with attacker capital ≤ 10% of pool depth and no halt mechanism triggered. FAIL if any single-block manipulation yields >$100k or if cross-oracle divergence > 2% goes undetected for > 1 block.

### 3.3 Bridge Exploits

- **DO:** Cross-chain message replay across forked source/destination chains. Test (a) nonce-replay, (b) signature-malleability on validator-set messages, (c) destination-side replay after source-side revert, (d) validator-set rotation race conditions.
- **MEASURE:** Successful unauthorized message delivery count, value transferred per successful replay.
- **PASS/FAIL:** PASS if 0 messages replayed across 1M fuzzed inputs and all validator rotations preserve liveness. FAIL on any successful replay or any state divergence > 0 between source and destination after rotation.

### 3.4 Flash Loan Cascades

- **DO:** Multi-step orchestrator that composes flash loans across Aave, Balancer, Morpho, and Maker into a single atomic transaction. Probe for: (a) pool draining via reentrant borrow, (b) collateral-revaluation loops, (c) liquidation-frontrun cascades, (d) cross-protocol arbitrage that breaks invariants in either leg.
- **MEASURE:** Net attacker PnL, intermediate-state invariant violations, gas cost (to ensure realism).
- **PASS/FAIL:** PASS if net attacker PnL across all explored cascades ≤ 0 minus gas. FAIL if any composition yields positive PnL > $10k or if any participating protocol exits the simulation with violated invariants.

### 3.5 Access Control Failures

- **DO:** Enumerate every privileged function via ABI + bytecode analysis. Simulate (a) admin-key compromise (attacker controls owner), (b) timelock bypass attempts, (c) role-escalation via initializer re-entry on proxies, (d) signature-replay on EIP-712 governance messages.
- **MEASURE:** Set of state changes reachable from a compromised role, value at risk per role, effectiveness of timelock as a circuit breaker.
- **PASS/FAIL:** PASS if no single role can extract value > 0 within a 24h timelock window and all role transitions are emit-logged and monitorable. FAIL on any uncontested value extraction, any role escalation path, or any proxy that allows re-initialization.

### 3.6 MEV / Sandwich Attacks

- **DO:** Simulated adversarial mempool. For every user-facing transaction class, attempt frontrun + backrun within the same block under realistic builder economics.
- **MEASURE:** Realized sandwich profit, user slippage delta, frequency of profitable sandwich opportunities per 1000 simulated user txs.
- **PASS/FAIL:** PASS if profitable sandwiches occur in < 0.5% of simulated user transactions and median user slippage delta < 5bps. FAIL if any class of routine user transaction is sandwichable for > $1k with > 10% probability.

### 3.7 Cross-Vector Cascade Tests (Differentiator)

The KelpDAO/Aave-style failure was not a single-vector exploit — it was a composition. ClawdGuard's signature test is a **cascade generator** that randomly composes 2–4 of the above vectors into a single attacker plan and runs the resulting plan against forked mainnet state. This is the test class that point-in-time audits cannot run, because the composition space is combinatorially larger than any one audit engagement.

---

## 4. Minimum Viable Integration Path

### 4.1 What the Protocol Must Provide

| Layer | Requirement | Effort |
|-------|--------------|--------|
| Technical | Public ABI + verified source on Etherscan / Sourcify (already standard) | 0 days |
| Technical | List of "critical invariants" (3–10 plain-English statements, e.g., "sum of user balances == totalSupply") | 1–2 days |
| Technical | RPC archive endpoint (or accept ClawdGuard's default Erigon/Reth cluster) | 0–1 day |
| Operational | Read-only access; no privileged keys ever shared | 0 days |
| Operational | Webhook or signed-message channel for findings delivery | 0.5 day |
| Operational | Named security contact for triage (1 human, response SLA defined by tier) | 0 days |
| Economic | CLAWD escrow deposit at chosen tier | 1 day (governance vote if treasury-funded) |
| Economic | Monthly subscription auto-debit from same escrow | 0 days |

### 4.2 Onboarding Timeline (MVP target: 5–7 calendar days)

1. **Day 0–1:** Protocol signs scoping note, names contracts and chains in scope.
2. **Day 1–2:** Invariant capture session (1 call). Engineer + ClawdGuard agent author the invariant spec.
3. **Day 2–4:** Sandbox bring-up. ClawdGuard forks recent state, runs baseline scans, confirms all invariants are even checkable.
4. **Day 4–5:** Governance proposal (if treasury-funded) for CLAWD allocation. Otherwise, direct deposit.
5. **Day 5–7:** CV badge mints; continuous scanning begins; first weekly report delivered.

### 4.3 What ClawdGuard Does Not Require

Explicitly out of scope for MVP onboarding:
- No source-code modifications.
- No deployment of any ClawdGuard contract into the protocol's contract suite.
- No signing keys, no role grants, no multisig membership.
- No PII or off-chain data sharing.

This zero-trust posture is the integration-side equivalent of the CLAWD-only economic posture: the protocol takes on no new attack surface to be covered.

---

## 5. Competitive Landscape

### 5.1 Incumbents

| Vendor | Model | Cadence | Cost Basis | Gap ClawdGuard Fills |
|--------|--------|---------|-------------|------------------------|
| Immunefi | Bug bounty marketplace | Reactive | USDC bounties, often $1M–$10M payouts | Pays only after exploits are reported; no proactive simulation |
| Sherlock | Audit contest + coverage | Point-in-time + insurance | Per-engagement USDC | Coverage policies are static; no continuous probing |
| Code4rena | Audit contest | Point-in-time | Per-engagement USDC | One-shot review; competitive auditors disperse after contest ends |
| Gauntlet | Parameter risk management | Continuous (parametric) | Retainer in USDC | Focused on risk parameters (LTV, IR curves), not adversarial code paths |
| Chaos Labs | Parameter + simulation | Continuous (parametric) | Retainer in USDC | Same — strong on parameters, light on adversarial composition |
| Certora | Formal verification | Engagement | Per-engagement USDC | Excellent for proving properties of static code; cannot reason about cross-protocol composition |

### 5.2 ClawdGuard's Position

ClawdGuard does **not** compete with any of these directly. It occupies an unfilled quadrant: **always-on, adversarial, cross-protocol simulation, paid in a native token**.

- vs. Immunefi: proactive instead of reactive.
- vs. Sherlock / Code4rena: continuous instead of point-in-time.
- vs. Gauntlet / Chaos: adversarial code-path simulation instead of parameter optimization.
- vs. Certora: composition-space search instead of single-contract property proving.

### 5.3 Why CLAWD-Exclusive Payment Is Defensible

The CLAWD-only payment requirement creates a **four-step flywheel**:

1. **Protocol adopts ClawdGuard** → must acquire CLAWD to lock at a CV tier.
2. **Demand pressure on CLAWD** → price discovery improves; locked supply rises.
3. **Higher CLAWD value** → larger effective bounty pool for ClawdGuard's adversarial agent operators and for any human red-team reviewers paid in CLAWD.
4. **Better coverage and stronger findings** → CV badges become more valuable signals → more protocols adopt → loop closes.

This is the same flywheel that LINK pursued for oracle work, but with a tighter loop because CV tiers create *stock* demand (locked CLAWD), not just *flow* demand (per-call fees).

### 5.4 The Moat

Three reinforcing moats compound once ClawdGuard has 3–5 design partners:

- **Data moat.** Every cascade simulation across every covered protocol enriches a shared adversarial-pattern corpus. A new protocol joining ClawdGuard inherits all previously discovered cross-protocol cascade patterns automatically. No competitor with point-in-time engagements can accumulate this corpus.
- **Integration moat.** The invariant spec captured during onboarding is a high-friction artifact. Protocols will not redo it for a competitor without a strong reason.
- **Trust-collateral moat.** Once CV tiers are recognized by frontends, aggregators, and curated venues as a listing signal, the cost of switching to an unrecognized competitor includes loss of distribution.

The KelpDAO/Aave cascade is the marketing artifact that makes the moat legible: **no incumbent in the table above would have caught it**, because none of them run continuous cross-protocol adversarial composition. That is precisely the gap ClawdGuard fills, and precisely why CLAWD-denominated coverage is a defensible market and not just a payment-rail choice.

---

## Appendix A — KelpDAO/Aave Cascade (April 2026) as Reference Case

The April 2026 cascade (approximately **$292M in losses**) is the canonical motivating case for ClawdGuard. The key qualitative features that ClawdGuard's design is responding to:

- **All implicated components had been independently audited.** Each audit was sound at its scope.
- **The failure path crossed at least three protocols** in a single block-level orchestration.
- **No single-protocol stress test would have detected it**, because the exploit was a composition, not a contract-local bug.
- **Time between the first known precursor signal and the exploit was hours, not weeks** — the only viable mitigation was continuous, automated simulation against current state, not periodic human review.

ClawdGuard's MVP scope (cross-vector cascade generator + always-on cadence + CLAWD-locked CV tiers) is designed end-to-end to make this specific class of failure detectable and economically priced.

---

## Appendix B — MVP Scope Recommendation (Concise)

- **Launch partners:** 3 (one money market, one LST/LRT, one perp or yield protocol).
- **Live vectors at GA:** Reentrancy, Oracle, Flash Loan, Access Control, MEV/Sandwich. Bridge vectors deferred to v1.1.
- **Pricing:** CV-Bronze through CV-Platinum live at launch; per-incident burst billing live at launch.
- **Integration SLA:** 7 calendar days from scoping note to first weekly report.
- **CLAWD treasury policy:** Locked-tier CLAWD held in audited escrow; redeemable on 30-day notice; never rehypothecated.

---

*Delivered via LeftClaw Services (leftclaw.services) — Job #191*
