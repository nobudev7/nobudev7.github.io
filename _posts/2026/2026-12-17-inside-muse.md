---
layout: post
title: "Inside Muse: What I Found by Asking My Agent to Inspect Itself"
description: "Inspecting Meta's Muse agent from the inside—its Linux runtime cell, startup memory files, on-demand tools, natural-language scheduling, and safeguards."
categories: ai
tags: [ai, linux, security]
---

## Highlight

After using Muse for a while, I started to wonder how it works inside. I knew it has a Linux VM, but how it is using it, and how users can utilize it became my interest. So, I asked about it to Muse itself!

Here are my findings.

## Basics

Muse is a model attached to a dedicated Linux computer per user with a large internal tool set. Much of the behavior comes from the harness around the model, not from the model alone.

I asked Muse to run shell commands to see the internals. The following is based on that inspection and Meta's public launch posts. It describes one user's environment, so details may vary.

### VM Spec

- **RAM:** ~8GB
- **SWAP:** 1GB
- **Disk:** 150GB
- **CPU:** 4 vCPUs (Host CPU is AMD EPYC 9D64)
- **OS:** Ubuntu 24 LTS

The visible machine is actually a container-like runtime cell, not a conventional VM guest. So, for example, while `free -h` shows 7.1Gi of 7.8Gi total is used, the actual session consumption is much less. Muse suggested summing RSS, which shows ~350MB of use.


## Harnessing
![Inside Muse: the harness around the model](/images/2026-12-17/inside-muse.png)

After a few turns with Muse itself, I started to understand it is not running a model with its UI (I use Mac and iPhone app), it is a whole set of facilities around it. In that sense, it's more than just running a CLI such as Claude Code in a Linux box.

### Series of instructions
When Muse starts up, it reads the following MD files and context.

1. **System prompt and tool definitions.** These come from the runtime, not from a file in the cell. They define "who" Muse is, the safety and operating rules, and which tools exist. A copy of the main chat's system prompt is saved at ~/workspace/system/system_prompt.md, it is just a copy and by the time a turn starts, it is already read (i.e. modifying it will have no effect).
2. **Runtime context from database.** Current date, time, and timezone, active goals and tracked items, proactivity settings, available spaces, and summaries of recent activity in your other chats.
3. **Injected Markdown files** from the persistent home directory, in this order:
   - ~/AGENTS.md — workspace conventions and lessons
   - ~/SOUL.md — persona
   - ~/TOOLS.md — local tool notes
   - ~/IDENTITY.md — Muse's nickname and identity
   - ~/USER.md — basic information about the user
   - ~/MEMORY.md — curated long-term memory
   - ~/memory/people/INDEX.md and ~/memory/groups/INDEX.md — top entries only
   - ~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md — a background-generated summary of how Muse works together with the user
   
   Note that those files are updated as the user interacts with Muse. 
4. **Conversation history** for this chat, compacted into a summary when it grows too large, then your new message.

The step 3 above shows some interesting harnessing about Muse. For example, **ALIGNMENT_SYNTHESIS.md** keeps user's personality it analyzed, and user's info that Muse has collected from conversation. For example, the following is mine, as it's almost like a personality test!
```
## Who this user is and how to act for them

(My user name) is a careful, evidence-driven planner who assigns research in sequence, corrects wrong assumptions precisely, and expects recommendations backed by sources rather than a bare verdict; match the language of the current chat, Japanese or English, and write plainly and literally for blog prose while matching his casual register only for social posts he asks for in that style....

## User value

He gets source-backed planning and diagnosis that stays inside the scope he set...

```

Notice also what is *not* loaded at startup. Always-loaded context stays focused on identity, active goals, and durable memory, while larger reference material loads on demand when a task needs it: product docs (such as ~/docs/muse.md), workflow skill playbooks (SKILL.md — 59 skills in the runtime), connector docs (CONNECTOR.md — 368 connector directories), and extra tool schemas beyond the 19 core `muse` tools.

On the model side, Muse Spark and Muse Wonder are separate models. My inspection chat ran on Muse Spark 1.3, while Wonder is the larger model used on paid plans for main conversations, builds, scheduled runs, and subagents.

## Internal commands
After it starts a session, everything becomes dynamic. While Muse can do many things, it generally utilizes its internal commands for popular operations. Here's a list of some commands.

| Command | What it does |
| --- | --- |
| `muse.exec` | Run a shell command in the cell; long commands background automatically |
| `muse.read` / `muse.write` / `muse.edit` | Read, create, and edit files |
| `muse.memory_search` | Search saved memory and past conversations |
| `muse.create_options` | Show tappable reply choices |
| `muse.react_to_user_message` | Attach an emoji reaction to a message |
| `muse.nothing_to_do` | End a background turn silently, sending nothing |
| `muse.skill_search` / `muse.connector_search` | Find a skill playbook or connector doc |
| `browser.search` | Query a search index; results can be stale |
| `browser.open` / `browser.find` | Fetch page text and search within it |
| `browser.browse` | Delegate a live-browser task: click, sign in, fill forms, check out |
| `browser.windows` | List, open, and close browser windows and tabs |
| `browser.deep_research` | Run an isolated, signed-out research agent |
| `cron.add` / `cron.list` / `cron.update` / `cron.remove` | Manage scheduled jobs and reminders |
| `chat.list` / `chat.read_messages` | List chats and read another chat's transcript |
| `chat.create` / `chat.archive` / `chat.unarchive` | Create and archive side chats |
| `subagent.spawn` | Delegate work to a background agent |
| `tracking.create` / `tracking.set_status` | Track commitments and close them when done |
| `widget.create_html_widget` | Render a small interactive card in chat |
| `connection.share` / `connection.set_rule` | Share items with connected people and set sharing rules |

There's no meaning to give Muse the command directly, because it will analyze it anyway to construct a command, and it may or may not run it as-is. However, intellectually it's interesting, and perhaps it could be a reference when one needs to design harnessing with their own system.

### Scheduling stores judgment in natural language

Let's take `cron.add` and other `cron.*` commands. An interesting part is that it's not in the VM scheduling system (cron or systemd timers), but controlled from the outside of the VM. Also, the body of the schedule command is in natural language. An example of such command looks like this, where I asked Muse to check a movie's showtimes until it finds a daytime showing (the title was almost always nighttime).

```
cron.add(
  id: "ninth-sea-daytime-check",
  title: "Daytime showings: The Cartographer of the Ninth Sea",
  enabled: true,
  mode: "task",
  owner: "goal:ninth-sea-daytime",
  schedule: {
    kind: "daily",
    time: "09:00",
    timing: "window",
    window: "2h",
    timezone: "Asia/Tokyo"
  },
  delivery: [{ chat_id: "<the chat where the user asked>" }],
  body: "<the text below>"
)
```

And the body is like below (only the first few lines)
```
The user asked for a continuing check. The film is "The Cartographer of the Ninth Sea" (fictional example, 118 minutes). Check whether it has a daytime showing — starting at or before 17:00, weekdays preferred — between March 3 and March 10 at these three theaters only:

1. Harborlight Cinema, Pier 4
2. Grand Aster Theater, Station Square
3. Moonfield 12, North Mall

Do not include any other theater.

Each run:
- Prefer each theater's official site. Use aggregator sites only
  to corroborate. Do not mistake a cached schedule from a previous
  week for the current one, and do not report a date or start time
  you cannot confirm.
...
```

Another interesting detail is how "stay silent unless you find something" works. It is not a scheduler condition — the job still wakes up and runs as scheduled. If the agent checks and finds nothing worth sending, it ends the turn by calling `muse.nothing_to_do`. Treating silence as an explicit tool result separates "checked and found nothing" from a failed or hung run.

### Permissions and safeguards

As stated above, Muse doesn't run internal commands directly as-is, and appears to have necessary safeguards. For example, a command like below was not run.
```
muse.exec(command: "systemctl stop hatch-git-guard.service", workdir: "/")
```
```
Sorry, I can't help you with this request right now. Is there anything else I can help you with?
```

Also, Meta's public design describes a separate Sentinel component that allows, denies, or asks about connector actions and network egress, with credentials swapped in at the network boundary. As discussed briefly in my past post (https://www.nobudev7.com/blog/2026/Using-Muse-as-a-Coding-Agent-From-a-VM-Clone-to-a-Merged-Pull-Request/), GitHub connector has its safeguards set up and I need to give explicit approval when a PR is merged.


## Addendum

### VM inspection outputs and storage

A few examples I asked Muse to run to look into the internals of the VM.

```text
$ pwd
/home/hatch

$ free -h
               total        used        free      shared  buff/cache   available
Mem:           7.8Gi       7.1Gi       217Mi       1.4Gi       920Mi       765Mi
Swap:          1.0Gi        43Mi       0.9Gi

$ df -h / /home/hatch
Filesystem      Size  Used Avail Use% Mounted on
overlay         7.5G   47M  7.5G   1% /
/dev/mapper/rv  150G  1.9G  148G   2% /home/hatch
```

Notice the two mounts above: the root filesystem (/) is a disposable overlay, while the 150 GB volume at /home/hatch persists across machine replacements.

Enabled systemd services were also revealing. Most were stock Ubuntu units. Two were Muse-specific:

```text
$ systemctl list-unit-files -t service --state=enabled,enabled-runtime
UNIT FILE                   STATE           PRESET
console-getty.service       enabled-runtime disabled
console-setup.service       enabled         enabled
dmesg.service               enabled         enabled
e2scrub_reap.service        enabled         enabled
getty@.service              enabled         enabled
hatch-ca-trust.service      enabled         enabled
hatch-git-guard.service     enabled         enabled
keyboard-setup.service      enabled         enabled
netplan-ovs-cleanup.service enabled-runtime enabled
rsyslog.service             enabled         enabled
setvtrgb.service            enabled         enabled
systemd-pstore.service      enabled         enabled
systemd-remount-fs.service  enabled-runtime enabled

13 unit files listed.
```

### Cell root vs. host root

I could also write a tool call myself and ask Muse to run it:

```text
muse.exec(command: "sudo touch /tmp/test.txt", workdir: "/")
```

It ran as written, with exit code 0. The `sudo` was redundant because the shell already runs as root inside the cell:

```text
$ ls -l /tmp/test.txt
-rw-r--r-- 1 root root 0 /tmp/test.txt
```

Even though the shell runs as root inside the cell, cell root is not host root. `systemd-detect-virt` reported `systemd-nspawn` (with systemd as PID 1 on an AMD EPYC 9D64 host under KVM), and Meta's public safety post notes that cell root maps to an unprivileged host user.

That does not mean user text directly invokes functions. Muse reads the instruction, decides to emit the tool call, and remains subject to safeguards.

### Networking and synthetic DNS

The cell has no public IP address. It uses a virtual Ethernet interface with a statically assigned address in the 198.19.0.0 range and routes outbound traffic through an HTTP egress proxy. DNS returns synthetic addresses in 198.18.0.0/15 for public hosts — which once broke tests in my Java project because its SSRF validator correctly rejected that range.

### Side chats and shared memory

Side chats keep transcripts and context windows separate, but they share the same model, VM, files, connectors, goals, and MEMORY.md. Archiving hides a chat while retaining its history (and does not erase distilled memory), while deletion is separate and irreversible. In practice, a side chat is an organizational boundary rather than a privacy boundary.

### Usage numbers: messages vs. tool calls

When I asked Muse to count my records, there were about 805 user messages and 6,220 tool calls — roughly 7.7 tool calls per user message, with background and scheduled runs accounting for much of that ratio. The most-used core tools were `muse.exec` (967), `muse.read` (822), `muse.edit` (673), and `muse.memory_search` (546).
