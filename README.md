# proven-better-new

A [Claude Code](https://claude.com/claude-code) skill that pressure-tests a product or startup idea using Mark Pincus's **Proven · Better · New (PBN)** framework, developed at Zynga.

## What it does

The core premise: human *instincts* are right about 95% of the time, but specific *ideas* are wrong about 75% of the time. PBN's job is to isolate the "innovation zone" so a product doesn't die for the *wrong reasons* before its genuinely novel bet is even seen by the market.

Given a product idea, the skill:

1. **Frames the idea** — restates it in one line and names the target audience + platform (Proven is always relative to an audience and platform, never abstract).
2. **PROVEN** — identifies the "best of breed" business model and product mechanics the idea must copy near-perfectly, grounded in real evidence (retention benchmarks, ARPU, market size) via web research rather than asserted from memory. States the #1 "wrong reason" failure risk.
3. **BETTER** — lists incremental improvements so obviously superior that 10/10 existing users would agree, applying a strict consensus gate (anything less than universal agreement gets reclassified as New).
4. **NEW** — names the single novel bet, assumes it's wrong (the highest-failure component), and requires 2-4 backup bets ready to test.

Output is a clear verdict (proceed / reframe / kill), a Proven table with cited evidence, a Better checklist with the consensus gate applied, and the New bet plus its backups.

## Install

Copy this directory into your Claude Code skills folder:

```bash
cp -R proven-better-new ~/.claude/skills/
```

Or place it in a project's `.claude/skills/` directory to scope it to that repo.

## Usage

```
/proven-better-new <product or startup idea>
```

Example: `/proven-better-new a Duolingo for cooking skills`

## Attribution

The PBN framework was developed by Mark Pincus at Zynga. This skill is an independent implementation of the publicly described framework for use as a Claude Code skill; it is not affiliated with or endorsed by Zynga or Mark Pincus.

## License

MIT
