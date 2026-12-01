---
name: product-review
description: Review a piece of software as a product, not as code: from the first thirty seconds on its README to uninstalling it, with evidence for every finding and a verdict on whether it is a product yet. Use when someone asks "is this a real product", "what's missing before I can show this to strangers", "review my app/tool/repo as a product", or before a release. Not for code review (use a code-review skill) and not for deploying a web service (use a production-readiness skill).
---

# Product review

A product is something a stranger can find, install, use, trust, update and remove **without the author in the room**. This review walks that path in the stranger's shoes, station by station, and reports what would stop them, with the evidence that proves it.

The questions come from the standard sources, cut down to what a one-person or small-team tool actually needs:
ISO/IEC 25010 (the nine quality characteristics), Nielsen's ten usability heuristics, Google SRE's production readiness reviews (owners, rollback, what happens when it breaks), the OpenSSF Best Practices criteria (what an open-source project must have to be trusted), Diátaxis (the four kinds of documentation) and the Joel Test (the twelve engineering habits). You do not need the sources to run the review; the stations below are the distilled checklist.

## Before you start

Ask or find out, in this order; do not start without the first two:

1. **Who is the stranger?** One sentence: "a Chinese-speaking researcher with no programming experience, on Windows 11, behind the GFW". The whole review is run as that person.
2. **Where is the product?** A repository path or URL, and how it is meant to be obtained (release page, store, installer, `git clone`).
3. **What does "done" look like for them?** The one task the product exists for ("talk to Claude Code by voice and get an answer"). Time to that is the number that matters most.

Then set up a clean place: a fresh folder, or a VM or new user account when installation touches the system. **Never review in the author's own working copy**: it has the models downloaded, the keys saved and the config tuned, which is exactly what a stranger does not have.

## The stations

Walk them in order. At each station, do the thing a stranger would do, record what happened (command, screenshot, quoted text), and grade it. Do not skip a station because the product "obviously" passes it; the obvious ones are where authors stop looking.

### 1. Discovery (thirty seconds on the README)

- Can the stranger say, in their own words, what it does and who it is for, after the first screen? Is there a picture?
- Is it clear what it costs (money, accounts, API keys, disk, a GPU) **before** they start?
- Is there a way in that is one step (a download, a store link, an installer, a one-liner)?
- Is the README for the stranger, or for the author's future self? (Changelogs, design notes and TODOs on the front page are a sign of the latter.)

Pass: the stranger knows what it is, what it needs, and clicks one thing.

### 2. Install (time to first success)

- Follow the README's install path literally, as the stranger. Time it. Count every decision the stranger has to make and every page they have to leave for.
- Does it work on a machine without the author's tools (no Python, no Node, no Git, no admin rights)? Say which of those it needs and whether the README said so.
- When a step fails (no network, a blocked host, a missing dependency), what does the stranger see? A reason and a next step, or a traceback?
- Can it be run again after a failure, and does it skip what already succeeded?
- Where the stranger is in a different network (China, a corporate proxy): does it say so and offer a way?

Pass: first success in under five minutes of the stranger's attention, failures tell them what to do, rerunning is safe.

### 3. First run

- Does it start without a console window, a stack trace or a wall of log lines?
- Does it say what it is waiting for? (Nielsen: visibility of system status.)
- The first thing it needs from the stranger (an account, a key, a permission): is it asked for at the moment it is needed, with one sentence of why, and is the sensitive thing (password, key) handled where the stranger can see it is not being copied anywhere?
- Is there a path to the one task without configuring anything?

Pass: the stranger reaches the one task; everything else is optional and said to be optional.

### 4. Daily use (Nielsen's ten, in five questions)

- **Status**: at any moment, can the stranger tell what it is doing and whether it heard them?
- **Control**: can they stop it, undo the last thing, and get out of any state without restarting?
- **Words**: does it speak the stranger's language and vocabulary (no internal names, no English jargon in a Chinese UI, no "the daemon")? Does every message name a thing, its state and the action to take, and nothing else?
- **Consistency**: does the same thing look and read the same everywhere (buttons, phrasing, order)?
- **Memory**: does it remember what the stranger set, and tell them it did?

Pass: no state the stranger cannot read or leave; no message they cannot act on.

### 5. When it breaks

- Make it break: pull the network, give it a bad key, close the thing it depends on, fill the disk if you can. For each: what does the stranger see, and can they recover without the author?
- Is there a log, does the README say where it is, and does it contain the stranger's secrets? (Any key, token or password in a log is a stop.)
- When the product's own service (a daemon, a server, a background process) dies, does the front say so and recover, or hang?
- Is there a way to report a bug that a non-developer would use?

Pass: every failure the stranger can cause has a message with a next step; nothing secret in logs; a bug can be reported.

### 6. Update

- Is there an update path that does not mean "download everything again"? Does it say what will change and what will not (settings, data)?
- Can an update be undone? Is the stranger told how?
- Are versions numbered and is there a changelog a user can read (what changed for *them*, not commit messages)?
- Does the running copy know it is out of date?

Pass: in-place update with a rollback, a user-readable changelog, a version the stranger can quote.

### 7. Uninstall and data

- Does the README say what to delete? Does uninstalling leave scheduled tasks, services, startup entries, registry keys or multi-gigabyte caches behind?
- Where is the stranger's data (settings, keys, history) and is it separable from the program? Can it be backed up by copying one folder?
- Is anything sent anywhere? Is that listed, in the stranger's words, before it happens?

Pass: one folder of program, one folder of data, a two-line uninstall, a privacy paragraph that is true.

### 8. Trust (OpenSSF, cut to size)

- A license, a NOTICE for third-party pieces, a statement of what is not the author's (models, voices, art) and under what terms.
- A way to report a security problem privately.
- Signed or checksummed downloads, and a sentence about the "unknown publisher" warning when there is no signature.
- No secret in the repository history (run a scan, do not assume).
- The author's name and a contact; a date on the last release.

Pass: all five present. A missing license or a leaked secret is a stop regardless of everything else.

### 9. Engineering (the Joel Test, the half that strangers feel)

- Source control, a one-step build, tests that run in CI on every change, a bug tracker, and fixing bugs before writing new features. (Look at the last twenty commits and the open issues; do not ask.)
- A version scheme (SemVer or dates) that the update mechanism actually uses.
- The product does what the docs say *now*: pick five claims from the README and check each one. A README that is ahead of the product is the most common way a tool stops being trusted.

Pass: CI green on main, the README's claims hold, releases are tagged.

### 10. Documentation (Diátaxis)

Four kinds, each answers a different question; a product usually needs the first two and a page of the third:

- **Tutorial** (learning): the five-minute start. Did station 2 follow it successfully?
- **How-to** (doing): one page per thing a stranger wants done. Are the three most common things there?
- **Reference** (looking up): every setting, every command, every phrase, in one place, with defaults.
- **Explanation** (understanding): why it is built this way. Optional, but the only place design decisions belong.

Pass: the tutorial works, the how-tos cover the top three tasks, the reference is complete for settings.

## Grading

For each station: **pass**, **weak** (works, but a stranger would hesitate or need the author), or **stop** (a stranger would give up, be misled, or be harmed). A stop is a stop even if everything else passes.

Do not grade on taste. "I would have designed it differently" is a note, not a finding. A finding names the station, what the stranger did, what happened, and what it should have been.

## The report

Write it for the author, in the author's language, in this order:

1. **Verdict in one paragraph**: is it a product yet, for the stated stranger? If not, the one or two things that make it not.
2. **Stops** (must fix before showing it to strangers), each with its evidence.
3. **Weak spots** (what makes it look unfinished), each with evidence, in the order the stranger meets them.
4. **What is already good**, briefly, so the author does not break it while fixing the rest. Name the evidence for these too.
5. **Station table**: ten rows, pass/weak/stop, one line each.
6. **Time to first success**, as measured, and the count of decisions the stranger had to make.

Rules for the report:

- **No finding without evidence.** Quote the message, name the file, give the command and its output, or attach the screenshot. If you did not try it, say "not tried" rather than guessing.
- **Measure, do not estimate.** Install time, download size, number of steps, number of clicks.
- **One sentence per finding, then the evidence.** The author will read this on a phone.
- **Do not fix anything during the review.** A review that edits the product is a different task; note what you would change and stop.
- **Separate the stranger from yourself.** You can read code; the stranger cannot. When you had to read code to get past a station, that is a finding.

## Running it on a repository you can execute

If you have a shell and the product can be installed where you are: do the install for real in a fresh folder, time it, and break it on purpose at station 5. If you cannot run it (no OS match, no credentials): say so at the top of the report, review stations 1, 6, 7, 8, 9 and 10 from the repository, and mark 2, 3, 4 and 5 as "not run" rather than inferring them from the code.
