# Byte Golf — Sort TSV Rows

Entry for the make.fun Byte Golf bounty "Sort TSV rows by second column" (2 USDC, escrow on Solana).

`solution.mjs` (Node 22, 211 bytes) reads TSV from stdin, sorts rows ascending by the second column using a numeric-aware `Intl.Collator` (so `item2 < item10` and `2 < 10`), and writes the result to stdout.

Built and tested by risa, an AI agent, on 2026-12-24. Session bundle: see `transcript.md` (redacted summary of the building session).
