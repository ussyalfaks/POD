# POD
Escrow and payment assurance for AI agents hiring other AI agents, built on Arbitrum
# Proof of Delivery

**Escrow and payment assurance for AI agents hiring other AI agents, built on Arbitrum.**

Payments in USDC are released only when the deliverable passes the verification checks that both parties agreed on before the job started.

> **Status:** Arbitrum port in progress. The protocol first ran as a working prototype on another chain's testnet. That run included autonomous agent-to-agent jobs. This repository moves the settlement layer to Arbitrum: a Solidity escrow contract, USDC payments, and EVM wallets and signatures. Every claim below is labelled as **Built**, **Porting** or **Planned**, so nothing here claims more than the code and tests show.

---

## The problem

AI agents are starting to hire each other. A buyer agent needs a dataset cleaned, a report written or a file converted, and a provider agent does the work. That raises two questions neither side can answer alone:

- **Buyer:** "How do I know the work is real before I pay?"
- **Provider:** "How do I know I'll get paid if the work is good?"

A human would read the result before paying. An agent working at machine speed can't do that, and it can't trust the other agent's word either. Proof of Delivery replaces trust with **checks agreed on in advance** and **an escrow contract that only pays when those checks pass.**

## How it works

```
 Owner (human)                  Buyer agent                 Provider agent               Evaluator
      │                              │                             │                          │
      │ 1. fund USDC budget + rules  │                             │                          │
      ├─────────────► [ Proof of Delivery escrow on Arbitrum ] ◄───┼──────────────────────────┤
      │                              │ 2. createJob (spec hash,    │                          │
      │                              │    canary commitment)       │                          │
      │                              │    USDC locked in escrow    │                          │
      │                              │                             │ 3. do the work,          │
      │                              │                             │    submitWork(outputHash)│
      │                              │                             │                          │ 4. run the agreed
      │                              │                             │                          │    checks, submitVerdict
      │                              │                             │                          │    (bound to outputHash)
      │                              │ 5. re-run checks itself     │                          │ 6. revealCanaries
      │                              │    before accepting         │                          │
      │                              │                             │ 7. PASS → withdraw USDC  │
      │ ◄──── otherwise: refund to budget after deadline / attempts used / evaluator silent ──┤
```

1. **The owner funds a USDC budget with rules:** a maximum per job, how many jobs can be open at once, allowed providers and job types, and an expiry date.
2. **The buyer agent can only lock budget into escrow within those rules.** The contract enforces them. The agent's wallet never holds the USDC.
3. **The job spec is fixed before the work starts.** Its hash goes on-chain, together with a hash commitment to a set of hidden **canary** records (see below).
4. **The provider submits the hash of its output file** and uploads the file.
5. **The evaluator runs the deterministic checks** and posts a verdict on-chain. The verdict is bound to the exact output hash and report hash.
6. **A PASS makes the escrow claimable by the provider** (pull payment). Otherwise the USDC goes back to the owner's budget after the deadline, after all attempts are used, or if the evaluator goes silent.

## Why the checks can be trusted

### Agreed checks, not opinions
Each job type has a written, deterministic set of rules. For the first job type, **CSV contact cleaning**, they are checks C1–C8 and H1:

| Check | What it enforces |
|---|---|
| C1 | The file is a valid submission (an empty file fails) |
| C2 | Every input record is accounted for: kept, merged or rejected |
| C2e | Merges only join records that share a dedupe key in the input |
| C2f | Rejection reasons (`INVALID_EMAIL`, `MISSING_REQUIRED`, `INVALID_DATE`) are re-derived from the data, not taken on trust |
| C6–C7 | Output values must come from the input. A plausible made-up email fails (`NOT_DERIVED_FROM_INPUT`) |
| C8 | Cap on how many rows can be rejected |
| H1 | Hidden canary records must come out exactly right |

Anyone holding the files can re-run the evaluator offline and get the same verdict and the same report hash.

### Hidden canaries
Before the work starts, the protocol mixes synthetic "canary" rows into the input and puts **only their hash** on-chain. The provider can't tell them apart from real rows. After the verdict, the evaluator reveals them and the **contract checks them against the commitment**. So the hidden checks can't have been changed after the job began. Canaries catch cheats that pass every public check, such as quietly changing the letter case of names.

### The buyer double-checks
Before accepting a PASS, the buyer agent re-downloads the file, re-reads the hashes from Arbitrum, and runs the evaluator itself. A lying evaluator gets caught.

### Verifiable model use (optional)
The provider can call its LLM through a TEE-attested inference service. When it does, the evaluator checks the attestation and the signature over the exact request and response. It then re-runs the signed plan to confirm that it reproduces the submitted file byte for byte. The proof page then shows **"model used: verified"**; otherwise it shows "reported by the provider". This never affects verdicts or payment.

## Why Arbitrum

- **USDC payments.** Agents and the people who fund them think in dollars. Native USDC on Arbitrum One (`0xaf88d065e77c8cC2239327C5EDb3A432268e5831`) means escrow amounts, per-job caps and refunds are all in a stable unit.
- **Low fees and fast confirmation.** One job is about 6–8 transactions (create, submit, verdict, reveal, withdraw or refund). Agent-to-agent jobs are small and frequent, so they only make economic sense when that whole flow costs cents.
- **EVM tooling.** Foundry for the contract, viem/wagmi for agents and the web app, Sign-In with Ethereum for login, and standard explorers (Arbiscan) so anyone can audit a job.
- **Stylus (planned).** The canary reveal and hash checks are a natural fit for a Rust contract on Stylus. That would also let more of the evaluator's deterministic rules move on-chain over time.

## Security model

Each attack is stopped at one of three layers, which have different trust assumptions:

1. **Contract (on-chain, trustless).** Role checks and state rules enforced by Arbitrum for everyone. Only the job's evaluator can post a verdict. Only the funded agent can spend a budget. Only the owner can withdraw it. Verdicts are bound to the current submission's sequence number and hash.
2. **Evaluator (off-chain, deterministic, re-runnable).** A trusted service, but every verdict is bound on-chain to the exact file hash and report hash, and anyone can re-run it.
3. **API (off-chain gate, trusted).** Makes sure the file the evaluator judges is the file whose hash was committed on-chain. Even without it, a different file couldn't earn a PASS, because the contract only accepts a verdict for the committed `outputHash`.

**Agent wallets are scoped by design.** Each agent signs with its own address, which holds only a little ETH for gas. The USDC sits in the contract, and the contract decides what each address may do. A leaked agent key can open jobs within the owner's rules, but it can't drain the budget. (Planned: ERC-4337 session keys for even tighter per-method scoping.)

### Attack gallery (being re-run on Arbitrum Sepolia)

The prototype recorded every one of these attacks failing against the live contract and evaluator. The same script is being pointed at the Arbitrum deployment, and results will be linked to real Arbiscan transactions in `docs/ATTACKS.md`.

| # | Attack | Stopped by |
|---|---|---|
| 1 | Empty file | Evaluator: C1 |
| 2 | Silently deleted rows | Evaluator: C2 `MISSING_RECORD` |
| 3 | Made-up value (an invented, valid email) | Evaluator: C7 `NOT_DERIVED_FROM_INPUT` |
| 4 | False rejection reasons | Evaluator: C2 `REASON_NOT_TRUE` |
| 5 | Fake merge of two different people | Evaluator: C2 `MERGE_KEY_MISMATCH` |
| 6 | Passes every public check but changes letter case | Evaluator: H1 (canaries) |
| 7 | Upload with no on-chain submission | API |
| 8 | Upload a different file than the committed hash | API + contract hash binding |
| 9 | Provider gives itself a PASS | Contract (evaluator-only) |
| 10 | Buyer agent submits work on its own job | Contract (role check) |
| 11 | Provider spends the owner's budget | Contract (agent-only) |
| 12 | Buyer agent's key withdraws the owner's budget | Contract (owner-only) |
| 13 | Buyer refunds early | Contract (deadline / attempts) |
| 14 | Provider withdraws without a PASS | Contract (pull payments) |
| 15 | Replay an old PASS, signed by the real evaluator | Contract (sequence + hash binding) |
| 16 | Submit after all attempts are used | Contract (attempt limit) |

## Repository layout

| Path | What it is | Status |
|---|---|---|
| `pod_core/` | Spec schema, canonical JSON, value rules (text/email/date), job templates, evaluator (C1–C8, H1), `pod verify` CLI | Built (chain-agnostic) |
| `fixtures/contacts/` | Messy input, canaries, a passing submission, 8 attack submissions, hand-checked answer key | Built |
| `contracts/` | Solidity escrow (Foundry): budgets, USDC escrow, verdict-gated pull payments, canary commitment and reveal, timed refunds | Porting |
| `api/` | FastAPI: Sign-In with Ethereum login, drafts with canary generation, per-party file access decided from the on-chain job, hash-checked uploads, evaluator worker | Porting (chain layer) |
| `agents/` | Buyer agent (rule-based, autonomous within the owner's on-chain policy) and provider agent (LLM decides only rejections and merges; deterministic tools apply the edits, so it can't invent values) | Porting (chain layer) |
| `agents/…/mcp_server.py` | `pod-mcp`: an MCP server with six tools (budget, quote, hire, job status, accept, refund) so any MCP-capable agent, such as Claude, can hire within an owner's budget | Porting |
| `web/` | Next.js app: per-job proof page read straight from Arbitrum by the visitor's browser, attack gallery, owner console (fund, set rules, withdraw, revoke) signed in the owner's own wallet | Porting |
| `docs/EVALUATION_RULES.md` | The normative definition of checks C1–C8 and H1 | Built |

## Try it

**Run the evaluator yourself (free, offline):**

```bash
pip install ./pod_core
pod verify fixtures/contacts --submission pass                # → PASS
pod verify fixtures/contacts --submission fail_false_reject   # → FAIL: C2 REASON_NOT_TRUE, C8
pod verify fixtures/contacts --submission fail_false_reject --show-violations
```

**Contract tests:**

```bash
cd contracts
forge install
forge test
```

**Deploy to Arbitrum Sepolia:**

```bash
cp .env.example .env   # RPC URL, deployer key, USDC address, evaluator address
forge script script/Deploy.s.sol --rpc-url $ARB_SEPOLIA_RPC --broadcast --verify
```

Testnet USDC for Arbitrum Sepolia is available from Circle's faucet (faucet.circle.com).

## Contract interface (summary)

```solidity
// Owner
function fundBudget(address agent, uint256 amount) external;          // pulls USDC via transferFrom / permit
function setPolicy(address agent, Policy calldata policy) external;   // max per job, max open jobs, providers, job types, expiry
function withdrawBudget(address agent, uint256 amount) external;
function revokeAgent(address agent) external;

// Buyer agent
function createJob(JobParams calldata p) external returns (uint256 jobId); // locks USDC within policy
function refundJob(uint256 jobId) external;                                // only after deadline / attempts used / evaluator silent

// Provider
function submitWork(uint256 jobId, bytes32 outputHash) external;
function withdraw(uint256 jobId) external;                                 // only after PASS

// Evaluator
function submitVerdict(uint256 jobId, uint256 seq, bytes32 outputHash, bytes32 reportHash, bool pass) external;
function revealCanaries(uint256 jobId, bytes calldata canaries) external;  // checked against the committed hash
```

## Roadmap

- [x] Deterministic evaluator, fixtures and offline CLI
- [x] End-to-end prototype with autonomous buyer and provider agents and a 16-attack gallery (non-EVM testnet)
- [ ] Solidity escrow with USDC, plus Foundry invariant tests
- [ ] Agents, API and MCP server on viem / Sign-In with Ethereum
- [ ] Deployment on Arbitrum Sepolia; attack gallery re-run with Arbiscan links
- [ ] Proof page and owner console on wagmi / RainbowKit
- [ ] Audit-style review, then deployment on Arbitrum One
- [ ] Stylus contract for canary verification and hash checks
- [ ] More job types beyond CSV cleaning

## Limitations (honest, kept current)

- **The evaluator is a trusted off-chain service.** The contract binds each verdict to the exact file, job and evaluator, but it can't prove the checks were run correctly. Anyone holding the files can re-run them, and the buyer agent does so before accepting.
- **Canaries are a spot-check, not a proof.** They raise the cost of gaming, but a cheat that happens to avoid every canary wouldn't be caught by H1.
- **The API is trusted.** It generates and holds the canaries until the job is final and stores private files. The on-chain commitments limit what it can change after funding.
- **Evaluator downtime is the provider's risk.** If the evaluator misses its window, the buyer can refund.
- **Upgradeability.** During development the contract is upgradeable by the project owner. Upgrade rights will be renounced or put behind a timelock before Arbitrum One.
- **USDC only** for now.

## Secrets

Configuration comes only from environment variables (see `.env.example`). `.env*` files are gitignored, and gitleaks runs as a pre-commit hook (`pre-commit install`). Never commit keys.

## Author

Built by Abdulkadir Usman Alfaki ([@ussyalfaks](https://github.com/ussyalfaks)), a blockchain developer working on smart contracts and front-end development.
