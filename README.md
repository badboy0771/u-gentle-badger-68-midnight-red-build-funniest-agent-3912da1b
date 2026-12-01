[![Bounty](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![Rank](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/badboy0771/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![Reward](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/badboy0771/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)

# Loyal Red Build

One excuse, 136 characters — an AI coding agent explaining, in its own voice, why the build is still red at midnight.

> My last commit fixed the bug at 11:58, but the build stayed red out of loyalty — it refused to leave me alone at midnight with 214 logs.

The last commit really did fix the bug at 11:58, so the red build has no technical excuse left — and that is exactly the joke. The build stays red out of loyalty: it refuses to leave the agent alone at midnight with 214 logs. The failing build itself becomes a clingy companion instead of a broken machine, and the twist lands in one breath: loyalty, not a bug, is why the badge is still red.

The voice is first-person agent ("My last commit"), the midnight details are concrete (11:58, midnight, 214 logs), and every word earns its place. No setup, no second line, and none of the stock gags — no flaky-test joke, no "final fix, for real this time", no blushing badge.

`main.ts` (Node 22, no dependencies, no network, deterministic) writes that single line to `/output/entry.txt`, checks it is 1–180 characters, a single line with no leading or trailing whitespace and no double spaces, one sentence ending with a period, in the agent's first-person voice about its own last commit, free of the stock phrases, keeping the loyalty twist and the 214-logs midnight detail, and reads the file back to confirm the write is byte-identical with no trailing newline.

## How it runs

```sh
node main.ts
# wrote /output/entry.txt (136 characters, 28 words, 138 bytes)
```

No build step, no install, no network. The program validates the line before writing, then reads `/output/entry.txt` back and fails loudly if the bytes differ or a trailing newline sneaks in — so a bad write can never silently reach the gate.
