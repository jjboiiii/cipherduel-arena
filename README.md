# CipherDuel Arena — Encrypted Card Duel

A fully on‑chain, privacy‑preserving, two‑player card duel. Hands are encrypted with FHE, rounds are resolved homomorphically, and only minimal outcomes ever surface.

---

## Contents
- Overview
- Game Rules and Flow
- Architecture (Mermaid diagrams)
- Smart Contract APIs
- Frontend Design
- Cryptography & Privacy Model
- Local Development & Testing
- Deployment (Sepolia)
- UX Walkthrough
- Balance & Anti‑Griefing
- Gas Profile
- Roadmap
- FAQ
- Troubleshooting
- Contributing & License

---

## Overview
CipherDuel Arena demonstrates competitive gameplay with on‑chain state while preserving hidden information:
- Encrypted cards per player (`euint8`)
- Encrypted hand sum & comparisons
- Decryption gated by user EIP‑712 permissions

> Key idea: strategy remains private until settlement; gameplay stays deterministic and auditable.

---

## Game Rules and Flow
- 2 players, up to 5 cards per player
- Each round players may Continue/Fold
- After 5 cards (or earlier if both fold), settlement compares encrypted hand sums
- Winner receives the pot; ties resolved deterministically

Round states:
1. Waiting → Matchmaking
2. Active → Rounds and card distribution
3. Reveal → Encrypted sums request
4. Ended → Winner recorded

---

## Architecture

```mermaid
flowchart LR
  U1[Player A Wallet] --> FE[Frontend]
  U2[Player B Wallet] --> FE
  FE -- encrypt & submit --> SC[CipherDuel]
  SC -- euint8/euint32 --> ST[(Encrypted State)]
  SC --> OR[Relayer/Oracle]
  OR --> FE --> U1
  OR --> FE --> U2
```

### Dataflow
```mermaid
sequenceDiagram
  participant A as Player A
  participant B as Player B
  participant FE as Frontend
  participant SC as Contract
  participant OR as Relayer

  A->>FE: Join match
  B->>FE: Join match
  SC->>A: Deal encrypted cards
  SC->>B: Deal encrypted cards
  A->>FE: Continue/Fold
  B->>FE: Continue/Fold
  SC->>SC: Round resolution (encrypted)
  SC->>OR: Request decrypt of sums (final only)
  OR-->>SC: Proofed clear sums
  SC->>SC: Decide winner, emit minimal events
```

---

## Smart Contract APIs (extract)
```solidity
function createMatch() external returns (uint256 matchId);
function joinMatch(uint256 matchId) external;
function continueGame(uint256 matchId) external payable; // stake
function fold(uint256 matchId) external;
function settleRequest(uint256 matchId) external;
function getEncryptedCard(uint256 matchId, uint8 player, uint8 idx) external view returns (euint8);
function getState(uint256 matchId) external view returns (uint8 state);
```

Events:
```solidity
event MatchCreated(uint256 indexed id, address indexed creator);
event Joined(uint256 indexed id, address indexed player);
event Round(uint256 indexed id, uint8 round, bool p1Continue, bool p2Continue);
event Winner(uint256 indexed id, address winner);
```

---

## Frontend Design
- React 19 + Vite + TypeScript
- Wallet: RainbowKit / Wagmi
- Reads: Viem; Writes: Ethers v6
- State panes: Lobby / My Matches / Active Match / History

UI conventions:
- No localStorage for secrets
- Decryption prompts via EIP‑712 with explicit time windows

---

## Cryptography & Privacy Model
| Item | Type | Location | Visibility |
|---|---|---|---|
| Cards | `euint8` | On‑chain | Encrypted |
| Hand Sum | `euint32` | On‑chain | Encrypted; revealed only at final settlement |
| Outcome | `address winner` | On‑chain | Public (minimal) |
| Per‑card decrypt | — | Off‑chain | Owner‑only via signed permission |

Notes:
- No plaintext cards on chain
- Only final sums decrypted (once per match)
- ACL ensures the contract & rightful users get appropriate access

---

## Local Development & Testing
```bash
# compile & test
npm i && npm run compile && npm test

# run app
cd app
npm i
npm run dev
```

Recommended:
- Enable gas reporter to track round costs
- Use a deterministic seed for reproducible fixtures

---

## Deployment (Sepolia)
```bash
npm run deploy:sepolia
# copy address/ABI to app config
node scripts/sync-frontend.js sepolia
```

---

## UX Walkthrough
1. Create a match with a small stake
2. Second player joins; initial cards are dealt (encrypted)
3. Players decrypt their own cards locally and choose Continue/Fold
4. After max cards or early convergence, request settlement
5. Contract requests final sums decryption; winner recorded

---

## Balance & Anti‑Griefing
- Late join cutoff
- Exact stake matching
- Timeouts with default fold (optional extension)

---

## Gas Profile (typical)
| Action | Gas |
|---|---:|
| createMatch | ~180k |
| joinMatch | ~450k (initial deal) |
| continueGame | ~220k |
| fold | ~60k |
| settleRequest | ~180k |

---

## Roadmap
- Proper poker hand evaluation
- Anti‑spam join deposits
- VRF‑assisted randomness
- Match replays (view only)

---

## FAQ
**Q: Can anyone see my hand?**  
A: No. Cards are encrypted and only you can decrypt locally.

**Q: What reveals on‑chain?**  
A: Only the minimal winner information and settlement event; no card plaintext.

**Q: What if I disconnect?**  
A: Optional timeout rules default to fold after grace period (configurable).

---

## Troubleshooting
- "Insufficient stake": match requires exact stake to join/continue
- "Not your match": ensure the selected matchId belongs to you
- "Decryption failed": verify EIP‑712 domain matches and permission window is valid

---

## Contributing & License
PRs welcome (tests required for new rules).  
License: BSD‑3‑Clause‑Clear