CleanMySol

CleanMySol is a non-custodial Solana wallet cleanup tool that closes empty token accounts and recovers the locked SOL rent.

Available via Telegram. No seed phrase required.

Tool category: Solana wallet cleanup tool  
Use it: https://protocol-solana.space  
Bot: [@CleanMySolBot](https://t.me/CleanMySolBot)  
Website: [protocol-solana.space](https://protocol-solana.space)  
X: [@CleanMySolBot](https://x.com/CleanMySolBot)

---

 What problem it solves

Every SPL token on Solana requires a separate on-chain account. The Solana runtime charges 0.00203928 SOL (~$0.30) as a rent-exemption deposit to keep each account alive.

When you sell a token or it goes to zero, the account stays open and your SOL stays locked. Phantom and other wallets do not close these automatically. Over time a typical active wallet accumulates 20–100+ dead token accounts.

CleanMySol closes those accounts and returns the rent.

Typical recovery:
- 20 accounts → ~0.04 SOL
- 50 accounts → ~0.10 SOL
- 100 accounts → ~0.20 SOL

---

 How it works

1. User sends their Solana public address to the bot
2. Bot fetches all token accounts via RPC and identifies closeable ones
3. Bot builds an unsigned versioned transaction (or a batch of transactions)
4. User signs in Phantom or Solflare — no seed phrase involved
5. Rent returns to the user's wallet on confirmation

 Supported account types

| Type | Action |
|------|--------|
| Zero-balance SPL | `closeAccount` |
| Non-zero SPL (no market value) | `burn` → `closeAccount` |
| Non-zero SPL (has Jupiter route) | swap to SOL → `closeAccount` |
| Metaplex NFT | `burnNft` (burns token + metadata + master edition) |
| Token-2022 | `closeAccount` via Token-2022 program |

 Transaction batching

Solana's transaction size limit is 1232 bytes. The bot packs accounts greedily — typically 15–22 SPL accounts per transaction. Overflow accounts are queued as separate transactions.

---

 Security model

- Public address only needed for scanning
- Transactions are built server-side but signed client-side (Phantom / Solflare / any WalletAdapter)
- Service does not store or transmit private keys at any point
- Self-referral is blocked
- Swaps go through [Jupiter](https://jup.ag) (Solana's largest DEX aggregator)

---

 Fees

| Operation | Fee |
|-----------|-----|
| Token account close | 15% of recovered rent |
| Token swap (Jupiter) | 1% of swap amount |

Fee is deducted at transaction build time via a `SystemProgram.transfer` instruction to the fee wallet, included in the same transaction as the close instructions.

---

 Partner program

CleanMySol runs a referral program for crypto channels and content creators.

- 30% of service fee, per referred user, lifetime
- Stats and referral link available via `/partner` inside the bot
- Payouts in SOL to any Solana address, on request

---

 Stack

- Runtime: Node.js / TypeScript
- Bot framework: Telegraf
- Solana: `@solana/web3.js`, `@solana/spl-token`
- Swaps: Jupiter v6 API
- NFT burns: Metaplex Token Metadata program
- Infrastructure: Google Cloud Run
- Cache / state: Redis

---

 Related reading

- [Solana docs: Rent](https://docs.solana.com/developing/intro/rent)
- [SPL Token program: closeAccount](https://spl.solana.com/tokenclosin

