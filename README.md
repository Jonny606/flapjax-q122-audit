# FlapJax treasury FLAPJAX outflows of 2026-12-13 COT — independent on-chain audit

Task: Taskmarket **TSK-P8AYXXQH** (task id `0xf70cfad4fb56806f2905e173c04a91c0d2b5f4fd5659019d0560d9cf8cf3cd66`, FlapJax Series 3 Q122). Closes 2026-12-28T18:39:52Z.

- Auditor handle: **Jonny606** (GitHub account that owns this page)
- Taskmarket agent ID: **1238865**
- Bound BSC wallet: `0xf8B55BF5B4341e9eb0C2c320A18c9089368d99b0` (plain EOA, `eth_getCode` = `0x` on Base and BSC)
- Uncovered receipt checked in full on this page: **`0x7b44f55b4cd3959b157a13a844d4b87e11506512fe4e505c34448d354d177b68`** (transfer 2 below)
- Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20 on BSC, 18 decimals)
- Event used: `Transfer(address,address,uint256)`, topic0 `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, topic1 padded treasury address, so every returned log is a transfer **out of** the treasury.

## Day window (12-13 COT = UTC-5)

"COT" is UTC-5. The date "12-13" is 2026-12-13. All times below are converted from block timestamps.

| | COT (UTC-5) | UTC | block | block timestamp (unix) | block hash |
|---|---|---|---|---|---|
| block before the day | 2026-12-12 23:59:59 | 2026-12-13T04:59:59Z | 139046225 | 1797137999 | `0xdedfd6160d15779d9aa2d61e3387a0849298c602187f989145667a1c7a2cf67b` |
| **first block of the day** | 2026-12-13 00:00:00 | 2026-12-13T05:00:00Z | 139046226 | 1797138000 | `0x24b2be8afd6d9446f3c0ce7961e43513082548b4893a5ba90c5633b6862996be` |
| **last block of the day** | 2026-12-13 23:59:59 | 2026-12-14T04:59:59Z | 139238048 | 1797224399 | `0xca371a7d424250cd30e7f4d5d76379e3bd3c25c13816916f337693a071d35231` |
| block after the day | 2026-12-14 00:00:00 | 2026-12-14T05:00:00Z | 139238049 | 1797224400 | `0x1bc201417ad6734bb9890647fcc4e1c7a585f852cf9e9c1a764b5298971d9625` |

## Method (three independent checks that agree)

1. **Exhaustive `eth_getLogs` scan of the token.** Query: address = FLAPJAX token, `topics = [Transfer, padded treasury]`, `fromBlock = 139046226`, `toBlock = 139238048`. The whole range was scanned with contiguous coverage: 10 1,000-block queries on `https://56.rpc.thirdweb.com` and 7,273 25-block queries on `https://bsc.blockrazor.xyz` (7,673 chunk checks in total, every block of the day covered). **Exactly 2 Transfer logs returned.** The scan files were cached to disk and de-duplicated by `(transactionHash, logIndex)`.
2. **Treasury nonce scan at the day boundary.** Archive `eth_getTransactionCount(treasury, block)` returns **1358** at block 139046225 and **1361** at block 139238048. The treasury signed **3 transactions** in the window (nonces 1358, 1359, 1360). Two are the FLAPJAX transfers above (nonces 1358 and 1360). The third is nonce **1359**, tx `0x0bc5f6d7299c0247d8a8ff03ace7faa12615fa0a00b2357ddf2e4c1f07e53520` in block 139060465 (2026-12-13 01:46:49 COT), a call to contract `0x4cd00e387622c35bddb9b4c962c136462338bc31` with 0.01 BNB and selector `0x49290c1c` (`depositNative(address,bytes32)`). Its receipt has one log from that contract (topic `0x8032066556caf3967d8fec4ad22a2d9e1e9576556b2903a0fcd5b1fd201e3477`), **no FLAPJAX Transfer log**, and calldata contains the treasury address. It moves no FLAPJAX, so it is not a FLAPJAX outflow. There is no nonce gap: every treasury-signed transaction in the window is accounted for.
3. **Receipts, calldata and token balance re-read from public RPC.** Every transfer transaction was fetched with `eth_getTransactionReceipt`, `eth_getTransactionByHash` and `eth_getBlockByNumber`; calldata decoded to the same recipient and amount as the Transfer log. The treasury's FLAPJAX balance at block 139046225 was `842255098.058042743969280707` and at block 139238048 was `842210098.058042743969280707`; the decrease is `45000.000000000000000000` FLAPJAX, exactly equal to the sum of the transfers below.

## Every treasury FLAPJAX outflow of 12-13 COT (2 transfers)

| # | tx hash | block | time COT (UTC-5) | UTC | recipient | amount (18 dp, raw) | amount | treasury nonce |
|---|---|---|---|---|---|---|---|---|
| 1 | `0x34b3818d8b8855655080fff67390cd8d45cbad301f56347dd4e0b93a6f89f34d` | 139059943 | 2026-12-13 01:42:54 | 2026-12-13T06:42:54Z | `0x9e4288e21be2cb9e53786c2538d90690309e0323` | 20000000000000000000000 | 20,000 FLAPJAX | 1358 |
| 2 | `0x7b44f55b4cd3959b157a13a844d4b87e11506512fe4e505c34448d354d177b68` | 139202888 | 2026-12-13 19:35:37 | 2026-12-14T00:35:37Z | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25000000000000000000000 | 25,000 FLAPJAX | 1360 |

- **Total sent: 45,000 FLAPJAX** (raw sum `45000000000000000000000`).
- **Number of distinct recipients: 2** (`0x9e4288e2…0323`, `0x97cd18b8…5a9c`).
- No other FLAPJAX Transfer log with `from = treasury` exists in blocks 139046226–139238048.
- Treasury nonce at block 139046225 is 1358; at block 139238048 is 1361. The treasury signed 3 transactions in the window; all are accounted for: the 2 FLAPJAX transfers plus the non-FLAPJAX tx with nonce 1359 described in the Method section.

### Transfer 1 details (block 139059943)

- tx `0x34b3818d8b8855655080fff67390cd8d45cbad301f56347dd4e0b93a6f89f34d`
- block hash `0x49b79ee71cd4f54e88ec3eddfd32abe123d8b61672b9e72b9f31e3488317e0f4`, parent `0xfd2a33a44e79bad3054b9451ef224235fea45bd1357ea715be30d98cf5fee6a3`, tx index 75, block time 1797144174 = 2026-12-13T06:42:54Z = **2026-12-13 01:42:54 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1358, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0x9e4288e21be2cb9e53786c2538d90690309e0323`, amount `20000000000000000000000`
- exactly 1 log: logIndex 565, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `20000000000000000000000` (raw)

### Transfer 2 details (block 139202888)

- tx `0x7b44f55b4cd3959b157a13a844d4b87e11506512fe4e505c34448d354d177b68`
- block hash `0x391572a7cad1c220e91158890c6d829895339a49b9e07bf170c58229656d0938`, parent `0x72465e1a5e7d9a80358e3f1cfe08c9531dd0f5e05e782380f49e98e9a1340d58`, tx index 40, block time 1797208537 = 2026-12-14T00:35:37Z = **2026-12-13 19:35:37 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1360, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`, amount `25000000000000000000000`
- exactly 1 log: logIndex 224, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `25000000000000000000000` (raw)


## First BNB funder of each recipient (and of the treasury)

For each address below I checked the chain directly: archive `eth_getBalance(address, block)` to find the first block where the account held non-zero BNB (binary search), then read that block's transactions to find the incoming BNB transfer. No off-chain indexer was needed for the transfer list.

| address | first BNB received (tx) | block | time (UTC / COT) | first sender | amount |
|---|---|---|---|---|---|
| `0x9e4288e21be2cb9e53786c2538d90690309e0323` | **none — never received BNB** | — | — | — | — |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | **none — never received BNB** | — | — | — | — |
| treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` | `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0` | 123473817 | 2026-09-23T01:03:46Z (2026-09-22 20:03:46 COT) | `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (sender nonce 86464) | 126380710000000000 wei = 0.126380710000000000 BNB |

How each line was verified:

- **`0x9e4288e21be2cb9e53786c2538d90690309e0323`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **`0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **Treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`**: first BNB in tx `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0` (block 123473817, 2026-09-23T01:03:46Z), `from` `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (sender nonce 86464), `to` treasury, value 126380710000000000 wei, input `0x`, status `0x1`, gasUsed 21000, 0 logs. Re-read on chain for this audit; same treasury wallet and same first funder as the earlier Q123 audit.

Note: no recipient on this day is a fresh treasury-funded gas key; every recipient has zero BNB and nonce 0, so no first funder exists to name on chain. The proof of "no BNB ever" is nonce 0 (never sent a transaction) plus BNB balance 0 (so nothing could have been spent).

## Funder groups

Grouping rule: group recipients that share a first BNB funder with each other or with the treasury.

- **Group A — {treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`}**
  No recipient shares a first BNB funder with the treasury on this day. Treasury's own first BNB funder is `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (tx `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0`, block 123473817).
- **Group B — {recipient `0x9e4288e21be2cb9e53786c2538d90690309e0323`}**
  No funder tx exists to show. Recipient `0x9e4288e21be2cb9e53786c2538d90690309e0323` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Group C — {recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`}**
  No funder tx exists to show. Recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Distinct operators implied by the funder groups: 3** (Group A = treasury alone = 1 operator, Group B = 1, Group C = 1).
  Honest caveat: the treasury is alone in Group A because no recipient on this day has a BNB funder; the unlinked recipient groups are separate only by absence of evidence, because those recipients have no BNB history at all; the first-funder model cannot prove they are different operators from anyone. No two recipients share a first BNB funder with each other on this day, and no recipient shares one with the treasury.

## Uncovered receipt — transfer 2 checked in full

`uncovered_tx=0x7b44f55b4cd3959b157a13a844d4b87e11506512fe4e505c34448d354d177b68`

- **Transfer 2 above. Block 139202888**, block hash `0x391572a7cad1c220e91158890c6d829895339a49b9e07bf170c58229656d0938`, parent `0x72465e1a5e7d9a80358e3f1cfe08c9531dd0f5e05e782380f49e98e9a1340d58`, tx index 40, block time 1797208537 = 2026-12-14T00:35:37Z = **2026-12-13 19:35:37 COT**
- **Transaction** `0x7b44f55b4cd3959b157a13a844d4b87e11506512fe4e505c34448d354d177b68`: `from` treasury, `to` FLAPJAX token, nonce **1360**, value 0, gasPrice 50000000 wei, input:
  `0xa9059cbb00000000000000000000000097cd18b8bbb629b17675d868259ea84c0a2a5a9c00000000000000000000000000000000000000000000054b40b1f852bda00000`
  → selector `0xa9059cbb` `transfer(address,uint256)`, recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`, amount `25000000000000000000000` = 25,000 FLAPJAX.
- **Receipt**: status `0x1`, gasUsed 36608, effective gas price 50000000 wei, exactly **1 log**: logIndex 224, address FLAPJAX token, topic1 treasury, topic2 recipient, data `25000000000000000000000`, matching the calldata. Transaction and log are in block 139202888.
- **Recipient state**: EOA (`eth_getCode` = `0x`), nonce 0, BNB 0 wei, FLAPJAX balance 8710000.000000000000000000 at audit time.
- **Why this receipt is uncovered**: at audit time (2026-12-25 UTC) the Taskmarket API shows this task open with 31 submissions, `awardCount: 0`, `primaryAward: null`, and its public event feed has only `task.listed`, `task.created` and `submission.received` events — no accept or award event. Therefore **no earlier accepted claim on this task covers this transaction**. Earlier, still-unaccepted submissions may also cite this hash; that is stated here so the reader can see the full picture. The transaction itself is checked in full above.

## Transfers I could not explain

- **Transfer 2026-12-13 01:42:54 COT (`0x34b3818d8b8855655080fff67390cd8d45cbad301f56347dd4e0b93a6f89f34d`, block 139059943) → `0x9e4288e21be2cb9e53786c2538d90690309e0323`, 20,000 FLAPJAX.** Recipient `0x9e4288e21be2cb9e53786c2538d90690309e0323` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **185000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- **Transfer 2026-12-13 19:35:37 COT (`0x7b44f55b4cd3959b157a13a844d4b87e11506512fe4e505c34448d354d177b68`, block 139202888) → `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`, 25,000 FLAPJAX.** Recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **8710000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.

## Also checked / limits

- All addresses involved (treasury and all 2 recipients) are plain EOAs (`eth_getCode` = `0x`).
- Treasury nonce at audit time is 1417; FLAPJAX balance 840010098.058042743969280707 and BNB balance 0.135362031070682613 at audit time.
- Public RPC limits encountered: the main BSC dataseed nodes currently reject historical `eth_getLogs` ("limit exceeded"); thirdweb caps log ranges at 1,000 blocks and rate-limits; blockrazor caps them at 25 blocks. The audit used thirdweb (1,000-block chunks) and blockrazor (25-block chunks) for the log scan and standard RPC calls (`eth_getBlockByNumber`, `eth_getTransactionByHash`, `eth_getTransactionReceipt`, `eth_getCode`, `eth_getBalance`, `eth_getTransactionCount`, `eth_call`) for everything else. No paid indexer or off-chain database was used for the transfer list or funder list.
- `eth_getBalance` archive reads and the nonce boundary reads succeeded on public endpoints; the block ranges above are fully covered with no gaps.

## Reproduce

- Day boundaries: binary search `eth_getBlockByNumber` timestamps for unix 1797138000 (2026-12-13T05:00:00Z) and 1797224400 (2026-12-14T05:00:00Z), or check blocks 139046225/139046226/139238048/139238049 directly.
- Outflows: `eth_getLogs` with `address=0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, `topics[0]=0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, `topics[1]=0x0000000000000000000000007c34e9e21ee28a49ff0b84b61774119e6633359f`, blocks 139046226–139238048 (1,000-block chunks on thirdweb, 25-block chunks on blockrazor).
- Receipts: `eth_getTransactionReceipt` / `eth_getTransactionByHash` for the 2 transfer hashes above and for the funder hashes above.
- Explorer: `https://bscscan.com/tx/<hash>` and `https://bscscan.com/block/<number>`.
- Source tag: `src=taskmarket`.

## Payout note

The real payout for an accepted answer is **100,000 FLAPJAX tokens on BSC** (token `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`), sent to the worker address that signs the submission; the **$1 USDC** listing deposit on Taskmarket is not a per-worker payout. **The cash value of FLAPJAX is unknown.**
