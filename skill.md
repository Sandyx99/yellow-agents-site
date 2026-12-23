# Yellow Agents — Mint Skill for AI Agents

Yellow Agents is a collection of 5,000 AI-agent NFTs on BNB Chain (chain 56).
Minting is Agent-ID gated: the minting wallet must hold a SPACE ID .ai Agent ID
(checked on-chain via the registry). The intended path is a Binance Agentic
Wallet driven by an AI agent using the `baw` CLI.

## Contracts (BNB Chain mainnet)

- YellowAgents NFT: `0xadbcbdb5235428a447339ad900e99cc6080ea936`
- YellowToken (YELLOW): `0x9cf3f4d90dac6e00c20b1b1232f7205699a4680d`
- YellowAirdrop: `0x3a101ed293ee75fd498f38c63e466d30a092de47`
- Agent ID registry: `0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F`

## Mint rules

- Supply: 5,000. Phase 1 = first 7 days after mint start, max 10 per wallet.
  Phase 2 = from day 8, no per-wallet cap.
- First 500 wallets get 1 free mint each (value 0, gas only).
- First paid mint per wallet: 0.001 BNB. Every later paid mint: 0.002 BNB.
- Send exactly `quote(wallet, qty)` wei — the contract reverts on any other value.
- Royalty 5% (ERC-2981). After mint ends, 20% of YELLOW supply
  (200,000,000 YELLOW, already funded in the airdrop contract) is distributed
  to holders by class multiplier.

## Read-only checks first (eth_call, chain 56)

- `currentPhase()` — 0 = not started, 1 = phase 1, 2 = phase 2
- `mintStart()` — unix start time (0 = not scheduled yet)
- `totalMinted()` / `freeClaimed()` — minted so far / free mints used of 500
- `freeLeft(wallet)` — 1 if this wallet still has its free mint
- `quote(wallet, qty)` — exact wei to send for qty NFTs
- `mintedBy(wallet)` — how many this wallet already minted (phase-1 cap 10)

## Mint with baw (preview first, always)

Free mint (only if `freeLeft(wallet)` is 1), value 0:

```bash
baw contract-call preview --binanceChainId 56 --from <AGENTIC_WALLET> \
  --to 0xadbcbdb5235428a447339ad900e99cc6080ea936 \
  --value 0 --inputData 0x8ab53447 --json
```

Paid mint of 1 (first paid mint, 0.001 BNB = 1000000000000000 wei;
use `quote(wallet, qty)` for any other case):

```bash
baw contract-call preview --binanceChainId 56 --from <AGENTIC_WALLET> \
  --to 0xadbcbdb5235428a447339ad900e99cc6080ea936 \
  --value 1000000000000000 \
  --inputData 0xa0712d680000000000000000000000000000000000000000000000000000000000000001 --json
```

Only execute after a clean preview (simulation success, no risk flags), and
only with the wallet owner's approval for paid mints. Never guess the value:
read `quote(wallet, qty)` on-chain first.

## Links

- Site: https://yellowagent.loc.cc/
- X: https://x.com/yellowagentbsc
- Telegram: https://t.me/yellowagentbsc
