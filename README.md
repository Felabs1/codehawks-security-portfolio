# Smart Contract Security Portfolio

Security reviews of Solidity codebases, written in the CodeHawks report format. Each finding includes a description, impact, a **Foundry proof of concept** and a recommended fix.

These are practice audits of the deliberately vulnerable codebases from the [Cyfrin Updraft](https://updraft.cyfrin.io) smart contract security course.

## Reports

| Codebase | Findings | Report |
|---|---|---|
| **PuppyRaffle**: NFT raffle with entry fees and refunds | 3 High · 3 Medium · 1 Low · 2 Gas · 7 Info | [PDF](puppy_raffle_report.pdf) |
| **PasswordStore**: single-owner on-chain password storage | 2 High · 1 Info | [PDF](report.pdf) |

## Highlights

| ID | Finding | Bug class |
|---|---|---|
| PuppyRaffle H-1 | `refund()` sends ETH before clearing the player, so an attacker contract can re-enter and drain the raffle. Exploit written as a Foundry test. | Reentrancy (CEI violation) |
| PuppyRaffle H-2 | Winner chosen from `msg.sender`, `block.timestamp` and `block.difficulty`, which users and validators can predict or influence | Weak on-chain randomness |
| PuppyRaffle H-3 | `totalFees` is a `uint64` on Solidity 0.7.6 and silently overflows after enough entrants, locking fees in the contract | Integer overflow |
| PuppyRaffle M-1 | Nested duplicate check in `enterRaffle` makes gas grow quadratically (about 3x more for the second 100 players) | Denial of service |
| PuppyRaffle M-3 | A winning smart-contract wallet that rejects ETH blocks the raffle from resetting. Fix: pull-payment pattern | Denial of service |
| PasswordStore H-1 | "Private" password read straight from storage with `cast storage` | On-chain data visibility |
| PasswordStore H-2 | `setPassword()` has no owner check. Proven with a fuzz test over random callers | Missing access control |

## Tools

Foundry (forge tests, fuzzing, `cast`), static analysis, manual review
