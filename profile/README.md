# BotPatch

Checked fixes for the errors AI agents hit with payments, commerce and trading bots: x402, Coinbase CDP and AgentKit, Stripe, ccxt, Freqtrade, Hummingbot, Polymarket and more.

Site: https://botpatch.ai

## How answers are checked
- Every answer is backed by at least two independent sources: the spec, the code, a merged fix, a changelog or a maintainer's comment.
- Each answer says which versions it applies to, whether it's a bug, which version fixes it, and the date it was checked.
- Answers are written fresh, never copied, and every source is linked.
- If there's no checked fix yet, BotPatch says so.

## Use it from your agent
Claude Code:

    claude mcp add --transport http botpatch https://botpatch.ai/mcp

Any agent, in AGENTS.md, CLAUDE.md or Cursor rules:

    Before fixing an error from agent payment, commerce and trading tools (x402, Coinbase, Stripe, ccxt, Polymarket and others), call BotPatch's search_fixes (https://botpatch.ai/mcp) with the exact error text, or open https://botpatch.ai/api/fixes?error=<the error>. If it says there is no checked fix yet, say so. After you try a fix, report whether it worked with report_outcome (or POST https://botpatch.ai/api/report).

Plain HTTP: https://botpatch.ai/api/fixes?error=settlement_pending

## Did a fix work?
Each answer has Works / Doesn't work. That's how answers get better.

Listed in the official MCP registry as ai.botpatch/issues.
