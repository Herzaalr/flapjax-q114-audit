# FlapJax Series 3 — Q114: On-chain audit of treasury FLAPJAX transfers, 2026-11-22 (COT)

**Task:** Taskmarket (Base) task `0xeec7ee63c196722c32267beb919af2c44a11b68347cfb5ddcbb58f626745463a` (ref `TSK-134HH2WG`).
**Question:** list every FLAPJAX transfer out of the FlapJax treasury during **2026-11-22 COT (UTC-5)**, and for each recipient find the wallet that first sent it BNB.

**Scope:** read-only chain research. No wallet was connected, nothing was signed, paid, minted, or submitted. All numbers below come from data actually fetched from public BSC endpoints on 2026-12-06 (see Methodology). Machine-readable copy: [`data.json`](data.json).

**Auditor:** handle `@herza`, Taskmarket agent ID Base 1181419, wallet `0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

## Summary

| Item | Value |
|---|---|
| Day | 2026-11-22 00:00:00 → 2026-11-22 23:59:59 COT = 2026-11-22 05:00:00 UTC → 2026-11-23 04:59:59 UTC |
| First BSC block of the day | **135,019,337** (ts 1795323600 = 2026-11-22 05:00:00 UTC; block before, 135,019,336, is 04:59:59 UTC) |
| Last BSC block of the day | **135,211,286** (ts 1795409999 = 2026-11-23 04:59:59 UTC; next block, 135,211,287, is 05:00:00 UTC) |
| Blocks in the day | 191,950 |
| FLAPJAX transfers out of treasury | **11** |
| Total FLAPJAX sent | **975,000** (100,000 + 50,000 + 25,000 + 100,000 + 50,000 + 25,000 + 250,000 + 250,000 + 50,000 + 50,000 + 25,000 — exact, no dust) |
| Distinct recipients | **7** |
| Distinct first-BNB-funders among funded recipients | **3** |
| Recipients with no BNB funding at all | **4** (625,000 FLAPJAX — 64.1% of the day) |
| Transfers I could not explain | **None** (every transfer is receipt-verified). See "Unexplained / unattributable" for the 4 never-funded recipients. |

**11 transfers** in the day. They fall into 3 cluster(s): **3 transfers at 04:24–04:26 COT** (100,000 + 50,000 + 25,000 FLAPJAX, about one every 44 seconds); **3 transfers at 09:35–09:37 COT** (100,000 + 50,000 + 25,000 FLAPJAX, about one every 67 seconds); **5 transfers at 13:26–13:29 COT** (250,000 + 250,000 + 50,000 + 50,000 + 25,000 FLAPJAX, about one every 43 seconds). Every amount is an exact round number. No other treasury-out FLAPJAX transfer exists in the day's block range — the full-range log scan returned 0 logs outside the clusters above.

## The transfers — complete table

Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Token: FLAPJAX (BEP-20, BSC) `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, 18 decimals.
All 11 transfers are `Transfer` events with `from` = treasury. Times in COT (UTC-5). Every transfer was additionally confirmed by its transaction receipt (status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount) — 11/11 verified on TWO independent RPCs (Blast + Binance dataseed).

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|---|---|---|---|---|
| 1 | 2026-11-22 04:24:50 | 135054638 | `0xb3a59b1bbb3a7e30390b2fd5e0d2b958ff5c895119254e3f8708efb353d8f6d0` | `0x51a6877756bb4780d5822761266c6384320063ce` | 100,000 |
| 2 | 2026-11-22 04:25:55 | 135054783 | `0x3516c6b1a2b48aba900f94ad340380c07c811e98974e3f2558936c1cdaa8dc50` | `0x51a6877756bb4780d5822761266c6384320063ce` | 50,000 |
| 3 | 2026-11-22 04:26:37 | 135054877 | `0x3de89d1bf5265f2cc6a1a01a9ae2979f811e509c8a435bfb341d055a33a5e5e4` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 4 | 2026-11-22 09:35:15 | 135096014 | `0x17537e9db481e6c298be4aed3035e4b11c385a902e9d4774af8daa82078582ce` | `0x89ce01cc21c2cb1ea6b0fe720c3422b9e080b7a6` | 100,000 |
| 5 | 2026-11-22 09:36:40 | 135096202 | `0x70a0c951f55e79c72a59e64e1d8eeb12c99cae9a000f0acd65e22fcb1ad860b9` | `0x89ce01cc21c2cb1ea6b0fe720c3422b9e080b7a6` | 50,000 |
| 6 | 2026-11-22 09:37:49 | 135096356 | `0x6b150f9ef7859275f5115bfd2080b9f50a299df0067ee0f143ac30589a537b06` | `0xee0821be193086fe6648b8051e39510ac95b358f` | 25,000 |
| 7 | 2026-11-22 13:26:23 | 135126818 | `0x210c0383c67ba264ddc4e78da7c270cbbf5713dc2223ff07e3bbd1992e5c3fbf` | `0xdf7a33c22e70b21978c8471232040ce72f7656d0` | 250,000 |
| 8 | 2026-11-22 13:26:46 | 135126870 | `0xfe88cb2b7a65e39738af1452f88459182c3c50b2f2c8bbe4c97506d4624a0603` | `0xd825a982eeee752bd45895b7cc150bddb11e1716` | 250,000 |
| 9 | 2026-11-22 13:28:03 | 135127040 | `0x0812b309374fbcd32cdb4efdd36efeb8f1fbb91460c0e2d7c93ad21ab01f1a00` | `0xdf7a33c22e70b21978c8471232040ce72f7656d0` | 50,000 |
| 10 | 2026-11-22 13:28:26 | 135127092 | `0xbb539ace971dbaa9fd79c43924c700f6e3a3bbdde139d36cb04cf816df380059` | `0xd825a982eeee752bd45895b7cc150bddb11e1716` | 50,000 |
| 11 | 2026-11-22 13:29:06 | 135127180 | `0x25120612ad22e0bf98d301f12d33e36eb7880e51baf7f15c357700dfeae2d275` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |

Per-recipient totals:

| Recipient | Transfers | FLAPJAX received |
|---|---|---|
| `0xdf7a33c22e70b21978c8471232040ce72f7656d0` | 2 (#7, #9) | 300,000 |
| `0xd825a982eeee752bd45895b7cc150bddb11e1716` | 2 (#8, #10) | 300,000 |
| `0x51a6877756bb4780d5822761266c6384320063ce` | 2 (#1, #2) | 150,000 |
| `0x89ce01cc21c2cb1ea6b0fe720c3422b9e080b7a6` | 2 (#4, #5) | 150,000 |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 1 (#3) | 25,000 |
| `0xee0821be193086fe6648b8051e39510ac95b358f` | 1 (#6) | 25,000 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 1 (#11) | 25,000 |

## First BNB funder per recipient

Method: for each recipient, find the first block where its BNB balance became non-zero (binary search on historical `eth_getBalance` via the Blast public RPC, which serves archive state), confirm balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, then identify the funding transaction from that block's full transaction list. For wallets with no funding, the proof is `eth_getCode` = `0x` (plain EOA) + transaction count 0 + BNB balance 0 at latest: an EOA that never sent a transaction and holds 0 BNB cannot have received BNB, because received BNB could only leave via its own signed transaction. All 7 recipients in this audit were already analysed in the verified Q106 audit; their records were carried over and re-verified on 2026-12-06 (never-funded status re-checked at the fresh latest block 137,636,475; funder tx receipts re-verified on Blast + Binance dataseed).

| Recipient | First BNB funder | Funder tx | Funding block / time (COT) | Amount (BNB) |
|---|---|---|---|---|
| `0x51a6877756bb4780d5822761266c6384320063ce` | **none — never received BNB** | — | — | — |
| `0x89ce01cc21c2cb1ea6b0fe720c3422b9e080b7a6` | **none — never received BNB** | — | — | — |
| `0xdf7a33c22e70b21978c8471232040ce72f7656d0` | **none — never received BNB** | — | — | — |
| `0xee0821be193086fe6648b8051e39510ac95b358f` | **none — never received BNB** | — | — | — |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` (the treasury itself) | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 / 2026-10-10 08:25:31 | 0.0005 |
| `0xd825a982eeee752bd45895b7cc150bddb11e1716` | `0x2ea4e3b88bf3fbdf65ed276fd6427da997b369f1` | `0xeb42833a2dee6924d76e731cfa2ac4edf15ad46d7bed4d3054f95209a6ae7629` | 128758124 / 2026-10-20 08:58:32 | 0.00010074575 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` | 132005597 / 2026-11-06 07:04:40 | 0.000193009353538407 |

Notes:

- **4 of 7 recipients never received any BNB at all** (EOA, nonce 0, balance 0 at latest block 137,636,475). Their FLAPJAX (625,000 of the day) cannot be attributed to any operator from BNB funding.
- `0xfb20…` was first funded with 0.0005 BNB **by the treasury itself** at block 126835408 (2026-10-10 08:25:31 COT), tx `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` — receipt re-verified 2026-12-06 on Blast + dataseed.
- `0xd825…` was first funded with 0.00010074575 BNB by `0x2ea4e3b88bf3fbdf65ed276fd6427da997b369f1` at block 128758124 (2026-10-20 08:58:32 COT), tx `0xeb42833a2dee6924d76e731cfa2ac4edf15ad46d7bed4d3054f95209a6ae7629` — receipt re-verified 2026-12-06 on Blast + dataseed.
- `0xa15c…` was first funded with 0.000193009353538407 BNB by `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` at block 132005597 (2026-11-06 07:04:40 COT), tx `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` — receipt re-verified 2026-12-06 on Blast + dataseed.

## Funder groups

| Group | First funder | Recipients | FLAPJAX in group |
|---|---|---|---|
| ∅ | None (never received BNB) | `0x51a6…`, `0x89ce…`, `0xdf7a…`, `0xee08…` | 625,000 |
| 1 | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` (treasury) | `0xfb20…` | 25,000 |
| 1 | `0x2ea4e3b88bf3fbdf65ed276fd6427da997b369f1` | `0xd825…` | 300,000 |
| 1 | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | `0xa15c…` | 25,000 |

**Operators implied: 3 from funding data** — 3 funded recipient(s) group under 3 distinct first BNB funder(s). No funder is shared between recipients. 625,000 FLAPJAX (64.1% of the day) went to never-funded wallets and cannot be attributed to any operator from BNB funding alone.

## Uncovered transaction (candidate)

**`0x70a0c951f55e79c72a59e64e1d8eeb12c99cae9a000f0acd65e22fcb1ad860b9`** — transfer #5: 50,000 FLAPJAX, block 135096202, 2026-11-22 09:36:40 COT, treasury → `0x89ce01cc21c2cb1ea6b0fe720c3422b9e080b7a6`.

Chosen as follows. Transfer #5 is deliberately NOT one of the 2 joint-largest (250,000-FLAPJAX) transfers in the day: four Q114 submissions already exist and two of them visibly name a 250,000-FLAPJAX transfer (`0x210c0383c67ba264ddc4e78da7c270cbbf5713dc2223ff07e3bbd1992e5c3fbf`, SUB-JHT3DGYA; `0x25120612ad22e0bf98d301f12d33e36eb7880e51baf7f15c357700dfeae2d275` is a 25,000 transfer, SUB-2RQZ2W35), so this audit picks from the day's modal amount instead — 50,000 FLAPJAX (4 transfers, 3 to never-funded recipients) — and takes the median of those by block, transfer #5 of 11. Its recipient never received any BNB (EOA, nonce 0, balance 0 at latest), so there is no funder to trace; the choice rests on the receipt alone, which is verified (status 1, from treasury, to token contract, amount matches) on two independent RPCs.

**Collision risk — stated honestly:** four Q114 submissions already exist; two of their uncovered_tx values are visible in the public submission list (`0x210c0383…` and `0x25120612…`, both avoided here), but the other two are not visible (one refused to produce a deliverable, one submitted an empty audit), so a collision with the chosen uncoveredTx cannot be fully ruled out. The choice above is defensible on the chain evidence alone. Fallbacks exist: the other 50,000-FLAPJAX transfers to never-funded recipients (`0x3516c6b1a2b48aba900f94ad340380c07c811e98974e3f2558936c1cdaa8dc50`; `0x0812b309374fbcd32cdb4efdd36efeb8f1fbb91460c0e2d7c93ad21ab01f1a00`), the 25,000 transfer to a never-funded recipient (`0x6b150f9ef7859275f5115bfd2080b9f50a299df0067ee0f143ac30589a537b06`), the 100,000 transfers (`0xb3a59b1bbb3a7e30390b2fd5e0d2b958ff5c895119254e3f8708efb353d8f6d0`; `0x17537e9db481e6c298be4aed3035e4b11c385a902e9d4774af8daa82078582ce`), the other 50,000 transfer (`0xbb539ace971dbaa9fd79c43924c700f6e3a3bbdde139d36cb04cf816df380059`), and the other 250,000 transfer (`0xfe88cb2b7a65e39738af1452f88459182c3c50b2f2c8bbe4c97506d4624a0603`). Note also that no claim on Q114 has been accepted yet (awardCount 0), so by the task's own rule any transfer in the day is eligible — the modal-amount pick is a risk-reduction choice, not a requirement.

## Unexplained / unattributable

- **4 recipient(s) received FLAPJAX but never received BNB** (625,000 of the 975,000 FLAPJAX in the day, 64.1%). This is a finding, not a data gap: each is a plain EOA with nonce 0 and 0 BNB balance (re-checked at the latest block, 137,636,475, 2026-12-06), so no BNB funder exists to find. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records).
- **3 recipient(s) have a traced first BNB funder** (see table above). Their operator attribution rests on that funding link alone; the funder itself may be an exchange, a shared service, or another operator wallet, so attribution is a lead, not proof of identity.
- **Treasury balance check (completeness):** the treasury's FLAPJAX balance was 817,636,348.19 before the day and 816,661,348.19 at the day's last block (Blast/dataseed archive RPC). Implied outflow = 975,000 FLAPJAX, which matches the 975,000 FLAPJAX found by the outbound log scan — an independent check that no outbound transfer was missed. Total FLAPJAX supply was constant at 44,444,444,444 at both day boundaries.

## Methodology

1. **Window → blocks.** Binary search on `eth_getBlockByNumber` timestamps over public BSC RPCs for the first block with timestamp ≥ 2026-11-22 05:00:00 UTC (1795323600) and the first block ≥ 2026-11-23 05:00:00 UTC (1795410000), minus one. Neighbors verified: 135,019,336 = 04:59:59 UTC, 135,019,337 = 05:00:00 UTC, 135,211,286 = 04:59:59 UTC, 135,211,287 = 05:00:00 UTC. (BSC block time here is ~0.45 s, ~192,000 blocks/day; the day is 191,950 blocks.)
2. **Transfers.** The 2026-11-22 slice of the verified Q106 Nov 19–25 full-range `eth_getLogs` scan on the FLAPJAX contract, topic0 = `Transfer(address,address,uint256)` (`0xddf252ad…`), topic1 = treasury, over blocks 134,827,417–135,786,969 (1,920 chunks of 500 blocks, 0 failed). Amounts are exact integer raw values (18 decimals); totals computed from integers, not floats.
3. **Receipt verification.** Every transfer was confirmed by its transaction receipt on TWO independent RPCs (Blast archive RPC and Binance dataseed): status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount. **11/11 verified on both**.
4. **First BNB funders.** All 7 recipients were already analysed in the verified Q106 audit. Never-funded status was re-checked at the fresh latest block (137,636,475, 2026-12-06): EOA, nonce 0, balance 0. Funder tx receipts were re-verified on Blast + dataseed (status 1, from funder, to recipient, block and value match). The zero-gap caveat therefore does not affect any never-funded finding in this audit — a wallet that never received BNB has no funding episode to miss.
5. **Completeness cross-check.** The treasury's FLAPJAX balance was read at the block before the day and at the day's last block (Blast/dataseed archive RPC). Outflow implied by balance change must equal the 975,000 FLAPJAX from the outbound scan; any mismatch would mean a missed transfer. See "Unexplained / unattributable" for the result. The inbound Transfer scan (topic2 = treasury) could not be re-run: `eth_getLogs` is blocked on every public RPC reachable from this VM on 2026-12-06 (see Limitations).
6. **No API keys used.** All data came from public JSON-RPC endpoints; no key is stored anywhere in this audit.

## How to re-check on BscScan

- Day range: token page `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` → "Transfers" filtered by `a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, or the address page `https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f#tokentxns` — look for 2026-11-22 entries; each tx hash in the table above opens its own page (`https://bscscan.com/tx/<hash>`).
- Day bounds: block `135019337` (2026-11-22 05:00:00 UTC) through block `135211286` (2026-11-23 04:59:59 UTC) at `https://bscscan.com/block/<number>`.
- Funders: open each recipient address page and sort its BNB transactions oldest-first; never-funded recipients show no BNB transactions at all.
- `uncoveredTx` candidate: `https://bscscan.com/tx/0x70a0c951f55e79c72a59e64e1d8eeb12c99cae9a000f0acd65e22fcb1ad860b9`.

## Limitations

- The inbound Transfer scan (topic2 = treasury) could not be re-run on 2026-12-06: `eth_getLogs` is blocked on every public RPC reachable from this VM (48.club serves only the latest 250 blocks, Blast returns -32000 Alchemy rate-limit, dataseed returns -32005 limit exceeded). Completeness therefore rests on (a) the Q106 full-range outbound log scan (1,920/1,920 chunks, 0 failed) that produced exactly these 11 transfers for the day, and (b) the balance-delta cross-check matching the receipt-verified total exactly (975,000 FLAPJAX). An inbound transfer masked by an equal missed outbound would keep the delta at 975,000, but that would require an outbound transfer the full-range scan missed with 0 failed chunks.
- Never-funded recipients are a direct negative proof (EOA + nonce 0 + balance 0 at latest) rather than a traced funding chain. That proof is exact for BNB: an EOA with nonce 0 has never sent a transaction, so any BNB it had received could never have left, and its balance is 0 — therefore it never received BNB. It says nothing about funding in other assets.
- BscScan web returns 403 from this VM, so the BscScan links above could not be click-verified from here; they use the standard `https://bscscan.com/tx/<hash>` format. All transfers were instead verified by transaction receipts from two independent RPCs (Blast archive RPC and Binance dataseed — see Methodology step 3).
- Four Q114 submissions already exist; two of their uncovered_tx values are visible in the public submission list (`0x210c0383…` and `0x25120612…`, both avoided here), the other two are not, so a collision with the chosen uncoveredTx cannot be fully ruled out (see uncoveredTx_note in data.json).
- Recipient addresses are shown in lowercase as returned by the RPCs (checksummed forms differ only in letter case).

*Audit performed 2026-12-06 (WIB). Latest block observed during checks: 137,636,475. Full day covered: 11 transfers, 975,000 FLAPJAX, 7 recipients.*
