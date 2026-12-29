# Linux Special Characters — Command Chaining (`;`, `&&`, `||`)

**Date:** 2026-12-29
**Type:** Study notes from a video lesson (not a hands-on lab yet)
**Source:** "Linux Basic Course - Special Characters" — Security Jordan, lesson 8 of 20, watched to 21:53 of 22:38.

> **Honesty note:** The screenshot below shows the **instructor's terminal** in the video, not my own execution. I studied the concepts from the lesson; hands-on practice on my own Ubuntu VM is still open (see "Open practice task").

## Objective

Understand how the shell decides whether to run a second command, using the special characters `;`, `&&`, and `||` — the basis for safe automation and scripting in system administration.

## Environment / Source

- Video lesson on YouTube (Security Jordan, Linux Basic Course, lesson 8/20).
- Instructor's environment in the video: Kali Linux, zsh shell, user `nero`.
- My own practice environment (pending): Ubuntu VM.

## Concepts Learned

Every command ends with an **exit status**: `0` = success, non-zero = failure (for example `127` = command not found). The special characters use this status:

| Operator | Meaning | Simple rule |
|---|---|---|
| `;` | Run both, always | Second command runs no matter what happened to the first. |
| `&&` | AND — run second only if first **succeeds** | "Do B only if A worked." |
| `\|\|` | OR — run second only if first **fails** | "If A failed, try B instead." |

### Examples observed in the lesson

```bash
whoami
# nero

pwd ; s
# /home/nero
# zsh: command not found: s
# -> With ; both commands run. pwd succeeded, s failed, both were attempted.

pwd || s
# /home/nero
# -> pwd succeeded, so s was skipped. No error shown.

s || pwd
# zsh: command not found: s
# /home/nero
# -> s failed, so pwd ran as the fallback.

s && pwd
# zsh: command not found: s
# -> s failed, so pwd was skipped. Nothing else ran.
```

(`s` is a deliberately invalid command in the lesson, used to force a failure.)

## Evidence

Instructor's terminal from the lesson (cropped to the terminal area only):

![Lesson terminal showing whoami, pwd with ;, && and || operators](lesson-terminal.svg)

## Result

- I can explain the difference between `;`, `&&`, and `||` and predict whether the second command will run.
- I understand that the shell uses the exit status of the first command to decide.
- Practical admin use: `apt update && apt upgrade` (upgrade only if update worked), or a fallback command with `||` when the first attempt fails.

## Key Concepts

- Exit status: `0` success, non-zero failure, `127` command not found.
- `;` = unconditional sequence.
- `&&` = conditional on success.
- `||` = conditional on failure (fallback).
- Command chaining is the foundation of Bash scripting and automation.

## Security Note

Chaining is powerful and risky: with `;`, a second command runs even if the first failed — for example a delete command could run after a failed directory change, in the wrong folder. Prefer `&&` for dependent steps so a failure stops the chain. Never chain commands you do not fully understand, especially with `sudo`.

## Lessons Learned

- The shell is logical: it checks success/failure after every command.
- Choosing the right operator prevents half-finished or dangerous operations.
- Watching is not doing: these commands still need practice on my own machine.

## Open Practice Task

- [ ] On my own Ubuntu VM, run and screenshot: `whoami`, `pwd ; ls`, `pwd && ls`, `s || pwd`, `s && pwd`.
- [ ] Add my own screenshots and results to this folder and mark the lab complete.
