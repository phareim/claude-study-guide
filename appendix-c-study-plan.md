# Appendix C — A 14-day study plan

Fourteen days at roughly 45 minutes a day, weighted toward where the points live. Domain 1 gets the most reading time (it's 27% of the exam) and the back half of the plan leans on Appendix B and the `claude-quiz` skill for scenario reps. Every day pairs a reading block with a short drill — five questions is usually enough to find a soft spot. If you have only 7 days, double up two consecutive rows per day. If you have 28, halve the pace and re-drill on alternate days.

## The schedule

| Day | Read | Drill |
|---|---|---|
| 1 | Chapter 0 (Fundamentals) + Chapter 1 first half | `/claude-quiz easy` × 5 |
| 2 | Chapter 1 second half | `/claude-quiz domain 1 medium` × 5 |
| 3 | Chapter 2 (Tools & MCP) | `/claude-quiz domain 2 medium` × 5 |
| 4 | Chapter 3 first half — CLAUDE.md, slash commands, skills | `/claude-quiz domain 3 medium` × 5 |
| 5 | Chapter 3 second half — rules, plan mode, CI | `/claude-quiz domain 3 hard` × 5 |
| 6 | Chapter 4 first half (4.1–4.3) | `/claude-quiz domain 4 medium` × 5 |
| 7 | Chapter 4 second half (4.4–4.6) | `/claude-quiz scenario extraction` × 3 |
| 8 | Chapter 5 (Context & Reliability) | `/claude-quiz domain 5 medium` × 5 |
| 9 | Appendix B questions 1–4 | `/claude-quiz weakest` |
| 10 | Appendix B questions 5–8 | `/claude-quiz weakest` |
| 11 | Appendix B questions 9–12 | `/claude-quiz hard` × 5 |
| 12 | Re-read your weakest domain chapter | `/claude-quiz exam-mode` × 5 |
| 13 | Anthropic Academy → *Claude Code in Action*, *Introduction to Model Context Protocol*, *Introduction to subagents* — pick the one that hits your softest domain | `/claude-quiz exam-mode` × 5 |
| 14 | Cheat-sheet review + full 12-question replay from Appendix B | `/claude-quiz summary --judgment incorrect` |

Days 9–11 are where the principles start fusing. Don't just check answers — write out the principle each question tests *before* reading the explanation. Day 12 uses `/claude-quiz stats` or `/claude-quiz domains` to pick the chapter to re-read; let the data choose, not your gut.

## Closing advice

Five questions a day across two weeks compounds far better than fifty in one evening — retention is the goal, not throughput. Run `/claude-quiz summary` once a week and re-read your own coaching on the rows you got wrong or partial; those notes are the most useful study material you'll generate. Don't peek at answers when you're stuck — say "hint" and let the trainer narrow the question. The moment of effort is where the reasoning sticks.
