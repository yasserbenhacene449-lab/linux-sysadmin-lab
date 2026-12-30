# Linux Environment Variables — Reading `$HOME`, `$USER`, `$SHELL` and `$PATH`

**Date:** 2026-12-30
**Status:** Hands-on lab completed by Yasser in the Ubuntu terminal; formal recall grade pending with the coach.

## Objective

Understand what environment variables are, why the system and programs read them,
and how to inspect the most important ones from the command line:
`HOME`, `USER`, `SHELL` and `PATH` — including the classic beginner fault of
wrong letter case (`$Home` instead of `$HOME`).

## Environment

| Item | Value |
|---|---|
| System | Ubuntu Linux (lab VM) |
| Hostname | `ubuntu-fc-uvm` |
| User in this lab | `root` (see the security note below) |
| Shell | Bash (`/bin/bash`) |
| Study source | Video lesson slide: `echo $[variable]` with `HOME`, `LOGNAME`, `PATH`, `SHELL`, `TERM`, `USER` |

![Lesson slide: echo $[variable] — HOME, LOGNAME, PATH, SHELL, TERM](./00-lesson-slide-variables.png)

## Tools

- Ubuntu terminal (Bash)
- `echo` — prints text or the value of a variable to the screen

## Why this matters (company view)

Environment variables are ready-made information the system keeps about the
user and the machine. Programs and scripts read them instead of asking every
time. For a System Administrator the most important one here is `PATH`:
it decides where the shell searches for commands. A broken `PATH` is a real
support fault — commands suddenly "do not exist" even though they are installed.

## Steps — every command explained

The pattern is always the same:

```bash
echo $VARIABLE
```

- `echo` = display on the screen.
- `$` = "read the value of the variable that follows".
- `VARIABLE` = the variable name, written **exactly**, including letter case.

### 1. Home directory

```bash
echo $HOME
```

`HOME` holds the path to the current user's home directory.
Result in this lab: `/root`, because the lab ran as the root user.

### 2. Current user

```bash
echo $USER
```

`USER` holds the name of the user currently logged in.
Result in this lab: `root`.

### 3. Current shell

```bash
echo $SHELL
```

`SHELL` holds the path of the user's default shell program.
Result in this lab: `/bin/bash`.

### 4. Command search path

```bash
echo $PATH
```

`PATH` holds a list of directories, separated by `:`, that the shell searches
in order when a command is typed without a full path.
Result in this lab:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
```

## Fault diagnosed and fixed: `$Home` returned nothing

| | |
|---|---|
| **Symptom** | `echo $Home` printed an empty line — no value, no error message. |
| **Cause** | Linux is case-sensitive. The variable is named `HOME` in capital letters. `$Home` is a different, non-existent variable, and Bash prints an empty value for a variable that does not exist instead of raising an error. |
| **Fix** | Re-typed the command with the exact name: `echo $HOME` → `/root`. |
| **Lesson** | Silence is not success. An empty result is also a result — check the spelling and the letter case first. |

## Evidence

Terminal output of the whole lab, including the empty `$Home` result and the
corrected commands:

![Terminal: echo $Home (empty), echo $HOME /root, echo $USER root, echo $SHELL /bin/bash, echo $PATH](./01-environment-variables-terminal.png)

## Results

| Command | Result | Meaning |
|---|---|---|
| `echo $Home` | *(empty)* | Wrong case — variable does not exist |
| `echo $HOME` | `/root` | Root user's home directory |
| `echo $USER` | `root` | Logged in as root |
| `echo $SHELL` | `/bin/bash` | Bash is the shell |
| `echo $PATH` | `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin` | 9 directories searched for commands, in this order |

## Key concepts

- An **environment variable** is a named value the system keeps ready for the
  user, the shell and programs — for example the home directory, the user
  name, the shell and the command search path.
- `$NAME` reads the value; `echo` displays it.
- Variable names are **case-sensitive**: `HOME`, `Home` and `home` are three
  different names, and only `HOME` exists by default.
- Other variables from the lesson slide, not yet tested in the terminal:
  `LOGNAME` (login name) and `TERM` (terminal type, e.g. `xterm-256color`).
- German professional sentence: *Die Umgebungsvariable PATH zeigt, wo die
  Shell nach Befehlen sucht.*

## Security note: working as root

This lab ran as `root`, which is visible in the prompt (`root@ubuntu-fc-uvm:~#`)
and in `$USER` / `$HOME`.

- **What is exposed:** root has full power over the whole system — every file,
  every setting, no permission barrier.
- **How an attacker uses it:** a compromised root session or a malicious
  script run as root can change or delete anything, install backdoors and
  hide its traces. Root access is the highest-value target on a Linux machine.
- **Risk level:** high in real company systems; acceptable only inside an
  isolated training VM like this lab.
- **Safe action:** work as a normal user and raise privileges only for the
  single command that needs them, with `sudo`. One mistake as a normal user
  breaks one account; one mistake as root can break the whole server.

## Lessons learned

1. Read variables with `echo $NAME` — `$` means "give me the value".
2. Letter case is part of the name in Linux; `$Home` is not `$HOME`.
3. An empty answer is information: the variable probably does not exist.
4. `PATH` explains where commands are found — and why they sometimes are not.
5. Root is for administration moments, not for everyday work; prefer a
   normal user plus `sudo`.

## Next step

Test `LOGNAME` and `TERM` in the terminal, then create and export an own
variable (for example `echo $MYNAME` before and after setting it) to see the
difference between a shell variable and an environment variable.
