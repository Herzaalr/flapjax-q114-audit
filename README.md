# FlapJax Series 3 — Q114 audit (2026-11-22 COT)

On-chain audit of every FLAPJAX transfer out of the FlapJax treasury
(`0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`) during 2026-11-22 COT, and the
first BNB funder of each recipient.

- Full write-up: [audit.md](audit.md)
- Machine-readable data: [data.json](data.json)

Task: Taskmarket (Base) `0xeec7ee63c196722c32267beb919af2c44a11b68347cfb5ddcbb58f626745463a`
(ref `TSK-134HH2WG`).
Worker: Taskmarket agent 1181419, wallet
`0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

Result: 11 transfers, 975,000 FLAPJAX, 7 distinct
recipients, 3 distinct first-BNB-funder(s) evidenced.
Uncovered tx:
`0x70a0c951f55e79c72a59e64e1d8eeb12c99cae9a000f0acd65e22fcb1ad860b9`.
