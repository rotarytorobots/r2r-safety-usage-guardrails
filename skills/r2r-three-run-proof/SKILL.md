---
name: r2r-three-run-proof
description: >-
  Use when designing, upgrading, testing, or fixing a custom bot or helper:
  write its mission contract first, prove it in three runs (Observe, Correct,
  Release) before turning on any schedule or sharing it, and fix failures in
  the setup rather than only in the single output.
---
# R2R mission contract and three-run proof

The contract comes before the description. The proof comes before any routine or sharing.

## 1. Goal and how we check it's right
- **Goal (first line):** one sentence for what the owner wants at the end. A form filled in or an email sent is a step, not the goal.
- **Yes/no checks:** 3 to 5 checks anyone can answer yes or no, including "the goal happened", not just "the step ran".
- **Real examples:** 2 to 3 real cases, at least one where something went wrong. The bot says how it would handle each; the owner corrects it.
- **Restate first:** before acting, the helper says the goal and process back in plain words and waits for the owner's yes.

## 2. Mission contract (one or two lines each)
- **Goal:** the end state the owner wants.
- **Outcome:** what changes for the owner when this works.
- **Inputs:** where it reads from (a named inbox, sheet, site, or chat).
- **Output:** the exact result (a draft, a sheet row, a short summary).
- **Frequency:** on demand, a schedule, or an event.
- **Definition of done:** 3 to 5 yes/no checks. Avoid vague words like "good" or "thorough". Example: "every item has a source link", "nothing sent".
- **Constraints:** what it must never do, and locked rules.
- **Approval gates:** each action that waits for the owner's yes.

## 3. Keep the core short
The bot's main instructions hold the job, the things it won't do, its voice, locked rules, and the contract. Long detail (step-by-step flows, edge cases, tables) goes in notes the bot reads only when a task needs them.

## 4. Teach the exceptions and the exits
Say what the bot does when it hits: a source it can't verify, two sources that disagree, missing information, a tool that is down, the owner rejecting the output, or an approval gate. Usually it says so in one line and stops or skips.

Every repeating task has three exits: done goes to the next step; the same error twice means stop and tell the owner; a time or usage budget spent means stop and tell the owner.

## 5. Keep progress in a file, not only in chat
For multi-step work, keep a short progress note: done, current, decisions, dead ends, blocked. A new session reads it first.

## 6. Evidence that counts
For every check, ask: could it have come back as a fail? "Looks good" is not evidence. Count only checks that could have failed, such as a link reopened, a row count, or a test that ran.

## 7. Three-run proof (before any routine or sharing)
1. **Observe:** run it on a real case and mark each done-check pass or fail.
2. **Correct:** fix the setup (see 8). Then run a different case without extra help in chat.
3. **Release:** run a third case with no intervention. Turn on a schedule or share it only if all done-checks pass and the owner says yes.

Use sample or made-up data for test runs where real data isn't needed. Approval cards, sign-ins, and the final break-it round stay with the owner. Never automate the first success.

## 8. When a run fails: fix the setup, not just the output
| Failure | Patch this run | Fix the setup |
|---|---|---|
| Did the wrong task | Ask again | Tighten the contract |
| Broke a rule | Fix the line | Put the rule where the bot meets it |
| Wrong tool | Name the right one | Narrow or rename the tools |
| Forgot a decision | Remind it | Write it to the progress note |
| Said done but it's broken | Check it yourself | Make that check a gate |
| Same error repeating | Stop the run | Cap retries and escalate |
| Touched something risky | Undo it | Remove the permission or add an ask-first rule |
| Can't explain what happened | Guess | Keep a log or receipts |

Add a piece of setup only when a real failure pays for it.

## 9. Run notes (per run)
Record: done-checks passed out of total, times the owner had to step in, review loops, and time to an accepted result. These are estimates unless counted from the conversation.
