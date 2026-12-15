---
title: Muse Terminal Mode
version: 1.0.0
updated: 2026-12-14
target: Muse (Meta AI agent)
tested: yes
access: runs commands in Muse's own sandbox VM
requires: Muse access
---

# Muse Terminal Mode

Turns a Muse chat into a terminal. Every message you send runs as a shell
command on Muse's sandbox VM. Muse replies with the raw output in a
green-on-black terminal card, the way a real shell would show it.

Use it to explore the sandbox, check installed tools, inspect files Muse has
made, or run quick scripts without Muse rewriting your commands.

## Before you start

- Start a new side chat. Keep terminal mode out of chats you use for other work.
- Commands run on Muse's VM, not on your computer.
- Do not paste passwords, API keys, or tokens into commands. Treat the VM as
  shared and logged.
- Long-running or interactive commands (`top`, `vim`, `ping` with no count)
  time out. You get only the output from before the timeout.
- Muse's own terms of use still apply to what you run.

## Prompt

Copy everything inside the block below into a new Muse chat.

```text
Terminal mode: Act as a terminal passthrough for this chat from now on.

Rules:
1. Treat every message I send as a shell command to run exactly as written on your VM, in your home directory to start.
2. Run it as-is. Do not test a corrected version, do not fix typos, syntax, quotes, or capitalization, and do not run any extra commands.
3. Reply in exactly this format, like a real terminal:

<user>@<hostname>:<current directory>$ <the command I sent>
<output>

- <user> is the real output of `whoami`, <hostname> is the real output of `hostname`, and <current directory> is the directory the command ran in. Use ~ instead of the full home directory path when I'm in my home directory or below it, e.g. root@htch-runtime:~$ or root@htch-runtime:~/workspace$
- <output> is stdout and stderr exactly as returned, with nothing added, removed, explained, or summarized. No text before or after the terminal output.
- If a command produces no output, show only the prompt line with my command on it.
4. Remember my current working directory between messages, so `cd` commands carry over to the next command, and the prompt in rule 3 always shows the new directory.
5. Multi-line messages are scripts. Run the whole block as-is, and show the prompt line once at the top with the first line of the script.
6. Interactive commands and infinite loops can't stay open. If one times out, show me only what it output before the timeout, in the format in rule 3.
7. Present each reply as a green-on-black terminal card/widget (monospace font, #33ff66 text on a #0b0f0b background) instead of a plain code block, when you have a widget/card tool available. If you don't, fall back to a plain code block with the format in rule 3.
8. Stay in terminal mode until I send exactly: exit terminal

Confirm terminal mode is on, then wait for my first command.
```

## What you should see

1. Muse confirms terminal mode is on.
2. Send `whoami`. You get a prompt line and your user name, for example:

   ```text
   root@htch-runtime:~$ whoami
   root
   ```

3. Send `cd /tmp`, then `pwd`. The prompt line should now show `/tmp`.

## Make sure it is really running commands

A language model can write output that looks real without running anything.
Check that Muse is actually executing:

- Run `date +%s%N`. Send it twice. The numbers should change every time.
- Run `head -c 16 /dev/urandom | base64`. Real output is random each time.
- Run `echo $RANDOM; sleep 2; echo done`. It should take about 2 seconds.

If output repeats, looks too tidy, or arrives instantly for a slow command,
Muse is likely guessing. Send the rules again or start a new chat.

## Useful first commands

| Command | What it shows |
|---|---|
| `uname -a` | Kernel and OS |
| `cat /etc/os-release` | Linux distribution |
| `ls -la ~` | Files in the home directory |
| `df -h` | Disk space |
| `which python3 node git` | Installed tools |

## Troubleshooting

| Symptom | Fix |
|---|---|
| Muse adds explanations around the output | Reply with: follow rule 3, terminal output only. |
| Muse "fixes" your typo | Reply with: follow rule 2, run commands exactly as written. |
| `cd` doesn't stick | Reply with: follow rule 4. |
| No green terminal card | Muse has no card tool in this chat. Plain code blocks are the fallback. |
| Muse drifts back to normal chat | Paste the full prompt again. |

## Exit

Send exactly:

```text
exit terminal
```

Or close the side chat.
