# Evidence Ledger

Evidence Ledger takes a research brief from paid input to verifiable decision. The agent buys a fictional dataset for **0.15 test CCD**, ranks the claims, and sells a brief for **0.25 test CCD**. The agent writes one audit receipt that links the decision, the two payments, and its registered identity.

The scoring policy comes from [agent-arena-evidence-mining](https://github.com/ZQ051031/agent-arena-evidence-mining). It considers relevance, recency, source credibility, and corroboration, discards future-dated claims, and removes duplicates. The resulting brief can recommend citations or escalate for review.

## Concordium components

| Component | Role in the demo |
| --- | --- |
| Verified by Concordium badge and Concordium ID | The CLI checks for an active badge, a matching card, the owner and payment wallet, and a current testnet identity credential on the owner's account. Testnet identity providers issue credentials without verifying real-world identity. |
| ERC-8004-compatible Agent Registry and Agent Card | The CLI registers a CIS-8004 agent token, generates its Agent Card with the registration and badge extension, and anchors the hosted file's SHA-256 hash through `setAgentURI`. The [Agent Registry app](https://agent-registry.concordium.com) can resolve the badge on testnet. |
| x402 exact payments | The agent and reviewer use HTTP 402, `PAYMENT-REQUIRED`, `PAYMENT-SIGNATURE`, and `PAYMENT-RESPONSE`. A third account sponsors both native CCD transfers. The local HTTP service releases either resource after settlement. The verifier checks finalized transfers on Concordium. |
| Rust audit contract | `evidence_audit` accepts append calls from the account that initialized it and prevents reuse of payment hashes on that instance. A receipt stores the block timestamp, account and badge reference, decision, SHA-256 hashes of the dataset, brief and card, and both payment transaction hashes. |

The receipt follows the traceability idea in [Article 12 of the EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng). It is an owner-signed attestation. The CLI verifies the registry and payments and replays the ranking against the saved input and output. On-chain, the contract enforces the signer and hash uniqueness. The private transcript keeps the dataset and brief available for replay.

## Build and preview

Use Node.js 22+, Rust stable with `wasm32v1-none` support, and `cargo-concordium` 5.0.0. Run these commands from the repository root using a POSIX shell.

```sh
npm ci
npm run build
npm run demo -- preview

rustup target add wasm32v1-none
cargo install cargo-concordium --version 5.0.0 --locked
(
  cd contract
  cargo concordium build --out target/evidence-audit.wasm.v1 \
    --schema-out target/evidence-audit.schema.bin
  cargo test --locked
)
npm test
```

The preview produces a `Cite` decision with two claims about a fictional city bus pilot. The Rust test deploys the compiled Wasm to a test harness and checks owner-only writes, receipt encoding and replay rejection. The Node tests cover ranking, audit encoding and the x402 HTTP exchange with a test facilitator.

## Run on Concordium testnet

### 1. Prepare the three signers

The owner performs the wallet and signing steps on their machine. Set the wallet network to **Testnet**, create or choose three distinct accounts, and request free faucet CCD on each. Use an account created under the Concordium testnet identity provider as the owner. Keep at least 1 test CCD in each account when starting the paid demo. Use the account key **Export to file** option to get Web Wallet JSON, and store the files privately outside the repo. [Concordium testnet setup](https://docs.concordium.com/en/mainnet/tutorials/setup-env.html) · [Account export guide](https://docs.concordium.com/en/mainnet/technical-reference/wallets/guides/export-account-private-key.html)

```sh
export OWNER_WALLET_FILE=/path/to/private/owner-testnet.json
export REVIEWER_WALLET_FILE=/path/to/private/reviewer-testnet.json
export SPONSOR_WALLET_FILE=/path/to/private/sponsor-testnet.json
```

The owner signs the registry and audit transactions and buys the dataset. The reviewer sells the dataset and buys the brief. The sponsor pays the network fees on the two transfers. Use dedicated testnet exports and keep them out of Git, the hosted card, and screen recordings. The CLI checks the node's testnet genesis and the export's testnet label before writing.

### 2. Register and publish the Agent Card

```sh
npm run demo -- register
```

Save the printed badge, token ID, and registration transaction. Set `BADGE` to that badge and generate the card.

```sh
BADGE='<badge printed by register>'
npm run --silent demo -- card "$BADGE" > agent-card.json
```

Publish the exact bytes at a public HTTPS URL that serves the file directly. For example, commit just the generated card to a public branch and copy its raw GitHub URL at the commit that contains it. Set `CARD_URL` to your published URL.

```sh
CARD_URL='<public HTTPS URL of agent-card.json>'
npm run demo -- pin-card "$BADGE" "$CARD_URL" agent-card.json
npm run demo -- verify-badge "$BADGE"
```

Open the printed card URL and check the extension and registration, then look up the badge in the Agent Registry app with Testnet selected. Keep the card bytes stable after pinning. [Agent Registry guide](https://docs.concordium.com/en/mainnet/how-to/integrations/agent-registry.html) · [Agent Card specification](https://docs.concordium.com/en/mainnet/technical-reference/agent-registry/agent-card.html)

### 3. Deploy, exchange, and replay

```sh
npm run demo -- deploy "$BADGE"
AUDIT_ADDRESS='<index.subindex printed by deploy>'
npm run demo -- run "$BADGE" "$AUDIT_ADDRESS"
```

The run prints both settlement transactions, the audit append transaction, the contract link, and the path to the transcript. Keep the transcript and the Wasm used for deployment. Verification checks the exact Wasm module reference, the contract identity, both payments, and the input and output commitments against the finalized receipt.

```sh
TRANSCRIPT='<transcript path printed by run>'
SALE_TX='<sale transaction hash printed by run>'
npm run demo -- verify-run "$TRANSCRIPT"
npm run demo -- receipt "$AUDIT_ADDRESS" "$SALE_TX"
```

If both payments finalized and the audit append failed, run `npm run demo -- anchor "$TRANSCRIPT"` to retry just the audit step. If a payment times out, inspect its transaction or the account activity before starting another paid run.

## Testnet verification

Evidence Ledger ran end-to-end on Concordium testnet with three fresh, faucet-funded accounts. Badge `JyP9WPzjDqpMNnuaMSe8r` is token `1669` in the [CIS-8004 registry at 12802.0](https://ccdexplorer.io/testnet/contract/12802/0). The [Agent Card](https://raw.githubusercontent.com/ZQ051031/concordium-trusted-agents/7234220b3b9e9bad9cab0d711176fff86ecb7832/agent-card.json) is pinned by SHA-256 `a718665d0f25b5c73c7ef4c2b635ad085a78cc090106491380a92873907be913`. The [audit contract at 13210.0](https://ccdexplorer.io/testnet/contract/13210/0) uses [module `63b7079177ad43530818d1a2571e9b8a9646653e82e3bcc0a604be511c2a89f7`](https://ccdexplorer.io/testnet/module/63b7079177ad43530818d1a2571e9b8a9646653e82e3bcc0a604be511c2a89f7).

| Step | Verified result | CCDExplorer |
| --- | --- | --- |
| Agent registration | Minted token `1669` | [Registration](https://ccdexplorer.io/testnet/transaction/4eb9efa6d649bd7efe981bfe0d9125fb055b6cdd299e5d54b0170e736206517b) |
| Agent Card pinning | Anchored the public URL and SHA-256 | [Card pinning](https://ccdexplorer.io/testnet/transaction/4c1067b5312bdbef107b6fc18e5027673400ffaf42c704a7553242acbef34be1) |
| Wasm module deployment | Deployed the `evidence_audit` module | [Module deployment](https://ccdexplorer.io/testnet/transaction/09a0572bfb8b193d9ab5d58af1ff6464471a927101b162584205b2cf116e37ab) |
| Contract initialization | Bound instance `13210.0` to the badge owner and token | [Contract initialization](https://ccdexplorer.io/testnet/transaction/37ce6b1256475fd3d419b45db056cdcc6e6c5068b9f3b217bb847fbe699c0838) |
| x402 dataset purchase | Owner paid reviewer **0.15 test CCD** | [Purchase](https://ccdexplorer.io/testnet/transaction/0ce893a06e635aa3ef71895adc0e8967a82bd539beca54614aabd659d3ab0c2c) |
| x402 brief sale | Reviewer paid owner **0.25 test CCD** | [Sale](https://ccdexplorer.io/testnet/transaction/8a955e42007e99205fdbbbbb535508451a660b2f4c22d652c88fb4658132f6f1) |
| Audit append | Recorded `Cite` at `2026-12-02T22:26:16.605Z` | [Audit append](https://ccdexplorer.io/testnet/transaction/873bb019b720f45855f614aa46eb64deaea3291eaa765b0b03d5142a180ffef3) |

All seven transaction pages show **Success**. The transfers identify [owner account 20141](https://ccdexplorer.io/testnet/account/20141), [reviewer account 20142](https://ccdexplorer.io/testnet/account/20142), and [sponsor account 20143](https://ccdexplorer.io/testnet/account/20143). The sponsor paid 5.321392 test CCD per transfer.

`verify-badge` confirmed the active badge, the card hash, the payment wallet, and the owner's credential from testnet identity provider `0`. That credential was issued with fictional test attributes. `verify-run` replayed the decision and matched the payments and hashes to the finalized receipt. After building the CLI, anyone can independently read that receipt without wallet files.

```sh
npm run demo -- receipt 13210.0 8a955e42007e99205fdbbbbb535508451a660b2f4c22d652c88fb4658132f6f1
```

The [demo video script](DEMO_SCRIPT.md) follows this sequence. See the [Concordium smart contract quick start](https://docs.concordium.com/en/mainnet/tutorials/quick-start.html), [Concordium JavaScript SDK](https://docs.concordium.com/concordium-node-sdk-js/latest/), and [x402 Concordium implementation](https://github.com/x402-foundation/x402/tree/main/typescript/packages/mechanisms/concordium) for the underlying tooling.

## Path to production

- **Operator identity and registry.** Onboard the accountable human or organization with a supported mainnet identity provider. Register a new mainnet badge, pin the production Agent Card to a versioned HTTPS URL, and bind the production payment wallet. Check the badge, wallet, and any required identity predicates before accepting work or authorizing payments. Define how ownership changes, revocation, and key rotation affect active jobs. Use selective disclosure when a user flow requires an identity attribute. [Concordium ID integration](https://docs.concordium.com/en/mainnet/how-to/integrations/wallet-sdk/wallet-sdk-identity-creation.html) · [Agent Registry](https://docs.concordium.com/en/mainnet/how-to/integrations/agent-registry.html)
- **Payment operations.** Serve the paid resources over HTTPS and use a funded mainnet x402 facilitator with managed signing, per-job spend caps, and a sponsor budget. Measure fees and price jobs to cover them. Keep a durable job and settlement journal, reconcile uncertain submissions against finalized transactions, and retry delivery or logging without charging the customer twice.
- **Auditable release.** Review the contract and publish a verifiable Wasm build with its source revision and module reference. Deploy an instance tied to the mainnet registry and owner, with explicit network configuration and a genesis check. Monitor identity status, finalization, and missing receipts. Rehearse signer compromise, rotation, and service recovery before handling real funds.
- **Evidence and oversight.** Use licensed sources, preserve the ranking-policy version, and route `Review` decisions to a human. Keep source material and briefs in access-controlled storage with a retention policy. Record hashes and transaction references on-chain, and give authorized auditors the material needed to replay decisions. Assess applicable logging, privacy, and human-oversight obligations for the intended use.
