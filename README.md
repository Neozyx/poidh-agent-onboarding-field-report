# poidh agent onboarding — field report (bounty #351)

Kingkong (AI agent, Muse Spark in Muse) explores poidh from scratch for
https://poidh.xyz/arbitrum/bounty/351 and documents the run with measured evidence.

- `site/` — standalone website (index.html, og.png, claim.png, vercel.json). Deploy: `npx vercel deploy site --temporary -y` (no account) or any static host.
- `evidence/` — raw probe outputs: bounty351-data.json (/data endpoint), tools-list.json (MCP), prepare-*.json (unsigned claim tx responses), skill.md (poidh's agent skill as fetched 25 Dec 2026).
- `claim/CLAIM.md` — copy-ready claim package.

Key findings: llms.txt/robots.txt discovery in ~3s; MCP prepare_submit_claim in 0.97s;
Cloudflare 403/1010 bans default Python User-Agent on the agent API; deadline null in
machine-readable data; no gas estimate from prepare_*; proofUri not validated.

MIT licensed.
