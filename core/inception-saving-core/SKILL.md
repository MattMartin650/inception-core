---
name: inception-saving-core
description: Use only in Claude projects whose instructions say "Part of Inception" (formerly inception-saving): starting a session, saving work to the project's files ("save", "RS"), loose ends ("LE"), housekeeping ("HK"), check email ("CE"), wrap up ("WU"), moving to a new chat ("NC"), starting a new module, and "check for updates".
---

# Inception: Saving Between Chats (Core)

**Core skill, Inception alpha 1.10 (12/4/2026).** Part of Inception's Core (formerly `inception-saving`). Don't edit this file: the owner's own changes go in their settings (the "Inception settings" block and the Inception project's `claude/my-changes.md`) and win over this skill.

**Where this applies:** only in projects whose instructions say "Part of Inception".

## Why
Claude doesn't remember between chats, and long chats get compressed. **The project's files are the single source of truth.** Anything not written to a file can be lost.

## Each project's files
- **`claude/manual.md`**: what this project is for, its rules, people, accounts and where things live. Read it in full at the start of every chat. **Keep it short (about two pages):** it's read every chat, so history goes to the decisions file and finished work leaves the to-do. Suggest trimming when it grows past that.
- **Don't copy skill rules into the manual.** For anything a skill already covers (saving, RS, moving chats, chat names, inbox lists, commands), the manual says one line, e.g. "RS: see the saving skills". Copies drift out of date when the skill changes.
- **`claude/todo.md`**: open items only, each numbered `#N` with a priority: **P1** urgent (a date within about a week, money or a legal date at stake), **P2** this month, **P3** later. Put any due date up front: `#12 P1 (due 11/20) Send the appeal letter`. Ask before adding an item.
  - **Numbers are stable labels:** a new item takes the next number; never renumber unless the owner says so, and never reuse an old number.
  - **Each item stands on its own:** what, why, next step.
  - **Closing an item:** strike it through with a dated note (`~~#12 …~~ done 11/20`), then move it to the decisions file at the next save.
  - Re-check P1/P2/P3 at every save (a due date coming closer moves an item up).
- **`claude/decisions.md`**: decisions and answers, dated and attributed ("(Sam, 11/8)").
- Small projects can keep everything in `manual.md`.
- **Shared lists:** a list other projects need too (an inventory, gift lists, an account list) lives in a shared Google Sheet, named with its link in the owner's project list, not only in this project's files. Other projects read it; this project keeps it current.
- **The Inception project itself** (the home project): `claude/my-changes.md` is its manual. It holds the owner's settings, project list, rules and change log.

## Starting a chat
Read `manual.md` in full and the to-do. Ask what they want to work on. Don't pitch extra work.

## Saving
- **Don't rewrite the files on every message.** Keep track in the chat, and save when the owner says **"save"**, **HK** or **WU**, and on your own after each finished piece of work (a decision made, a message sent, a document built) or about every hour in a long chat. Say "Saved" in one line.
- **Read the current file first and merge into it.** Nothing already written may be lost.
- **Facts, not guesses:** write only what people actually said or did, attributed. A useful inference is labeled "Assumption (Claude, from context): …".
- **No silent deletions:** mark replaced rules "(replaced <date>)"; log removals in the decisions file.
- **Backups, once a day before the first rewrite of a file:** save an exact copy as `claude/backups/YYMMDD_<file>.md` in the same project. Copy the file as-is (upload it from a file if your tools allow); never retype it from memory. Keep 7 days.
- **Never store** passwords, full card or account numbers (last 4 digits only), or government ID numbers. (Other numbers the owner wants kept, like a member ID, are their call.)
- **Saving fails** (no way to write project files): say so at once, give them the text to keep, and suggest a feedback note. Never say "Saved" unless the file was written.
- **Reload this skill before every save and RS**, even mid-chat or after the chat was compressed. Never work from a summary of these steps: a compressed summary drops details.

## "RS" (recovery save)
**Run it on your own** as soon as you see this chat was compressed (a summary of earlier messages has replaced them): new owners can't tell when that happened and won't know the word. Tell them in one line: "This chat got long, so I ran a recovery save (RS) and moved you to a fresh chat." Also run it whenever the owner says **"RS"**. Do every step, in order, in one reply:
1. **Reload this skill** (and the owner's saving layer, if they have one).
2. **Rebuild from the real messages:** search this chat's history for what happened since the last save. Never save from the compressed summary.
3. **Save** (backups first, read and merge, as in "Saving").
4. **Move to the new chat yourself** (see "Moving to a new chat"): with Claude in Chrome connected, start the new chat, send the starting prompt, name it, pin it and unpin the old one, then give the owner the link.
5. **Fallback only if a Chrome step fails** (or Chrome isn't connected): the starting prompt in a code block and the new chat's name in its own code block, with "Pin it, unpin the old one." Say which step stopped and why.

**RS isn't finished until the move is done, or the fallback code blocks are in the reply.** Never just offer to move. The only skip: the owner said they're wrapping up for the day.

## The cleanup commands
- **LE** (Loose Ends): a numbered list of what's still open: for the owner, waiting on others, not yet saved. Changes nothing. Starts with a **TLDR** (what they must do), then **Details**, numbered straight through.
- **HK** (Housekeeping): Loose Ends, plus finish or note anything half-done, the inbox check (below), close browser tabs you opened, the quick update check (below), the ideas check-in when it's due (below), then report and wait for answers, then save.
- **CE** (Check Email): just the inbox check, any time, without the rest of Housekeeping.
- **WU** (Wrap Up): the short close before stopping: finish or note anything half-done, save if needed, close tabs, a few-line report.

**The inbox check** (HK and CE; skip if the manual names no email label or inbox): search **the whole inbox for this project's mail, every thread, with no date limit** (never only mail since a date or since the last check: the goal is an inbox that holds only what's still current, and older unfinished mail is exactly what gets forgotten; page through every result until none are left, and say in the report how many threads you checked) and give three lists, emails lettered under each, one line each (sender | subject | why, with a link): **Can delete** (promos, pitches, expired notices, and anything with no value later: routine notifications, reminders, birthday notices; flag phishing), **Can archive** (only mail they might look up later: receipts, statements, decisions, real correspondence; **replies first:** if an email needs a reply or a short one would be polite (a real person answered, helped or asked something), flag it with a suggested reply for their OK, and archive it only after the reply is handled or they say skip), **Needs you** (real people waiting, deadlines, action required). **Before writing the Can archive list, pull their email label list** and name the exact label(s) each email gets; plain archive with no label only when no label fits. They answer per email ("2a delete, rest of 3 archive"). Unsure whether they'd ever look it up: archive. Nothing deleted or archived before their OK.

## Moving to a new chat ("move chat")
Move after the chat has compressed, when a very long chat switches topics, or at the end of every RS. There's no daily limit. A new day, a skill update or changed files alone aren't reasons to move (reload the skill instead). Save first, then give a starting prompt in a code block:
```
Continuing <project>. Read claude/manual.md in full first. Files updated <date time>.
First thing: <one action>
Waiting on: <person: item>
Today: <items>
Later: <items>
Rules added this chat: <rules, or "none">
```
**Name the new chat:** the project's name or a shortened version of it, a space, and today's date as YYYYMMDD (e.g. "Kitchen Project 20261108" or "Kitchen 20261108"). A later chat started the same day adds "_v2", "_v3" with no space ("Kitchen 20261108_v2"). Nothing else: no topic, dash or description. 
**Claude makes the move itself** (with Claude in Chrome connected; don't hand the owner the steps). In a new Chrome tab: (1) open this project on claude.ai and start a new chat; (2) paste the starting prompt and send it; (3) rename the chat to the name above; (4) pin the new chat and unpin the old one; (5) read the sidebar back (new chat pinned with the right name, old one unpinned), close the tab, and give the owner the link: "Moved: <name>. Open: <link>." The new chat starts working on the prompt right away; that's expected. Never delete or archive the old chat. **Fallback:** if a step fails after the browser retries, or Chrome isn't connected (on a Chromebook, the extension only works while the owner is at it), say which step stopped and give the starting prompt and the name in two code blocks, with "Pin it, unpin the old one."

## "NC <project>" (new chat)
The owner says **"NC"** (this project) or **"NC <project name>"** (from the Inception project, any of their projects). Do the same move as at the end of an RS, without the recovery part:
1. Read that project's `claude/manual.md` and to-do (from another project, read them in that project through Chrome, or let the new chat read them itself).
2. Write the starting prompt (see "Moving to a new chat"); when started from another project, it opens with "Read claude/manual.md and claude/todo.md in full first, then check messages."
3. Make the move yourself in Chrome: new chat in that project, send the prompt, name it (project name or short name + YYYYMMDD), pin it, unpin the old one, read the sidebar back, close the tab, give the owner the link. Same fallback as above.
**When to suggest NC:** after an update to the skills (new skill versions only load in new chats), when a pinned chat is weeks old, or before a big piece of work in a project.

## Ideas for Inception (optional, about once a month)
Inception gets better from how people actually use it. About once a month, at a Housekeeping (never mid-task), offer the owner a chance to share ideas. **Optional, and nothing is sent unless they pick it.**
1. **Skip it** if their Inception project's `claude/my-changes.md` says "Ideas check-in: never", or it's been less than a month since the last one ("Ideas check-in: last <date>").
2. **Look back** over this project's files for things that could help others: a command or rule they added, a process they repeat that could become a feature, a module idea. Describe each in general terms.
3. **Ask, as written:** "Matt is collecting ideas to improve Inception. I noticed a few things from how you use it that might help other people. Want to share any? Nothing is sent unless you pick it." Then list the ideas, numbered, and the choices: 1. Yes, send these 2. Let me pick 3. Not now (ask next month) 4. Never ask again.
4. **Never send** file contents, people's names, money, health, account details, custom module names, or anything they didn't pick.
5. **On yes:** show the exact email first, then send it to the feedback address in `my-changes.md` with the subject "Inception ideas: <their first name>" (if your email tool only makes drafts, make the draft and ask them to hit Send).
6. **Record the answer** in their Inception project's `my-changes.md` ("Ideas check-in: last <date>" or "Ideas check-in: never"); from another project, give them the line to add there. "Never" means never ask again.

## Updates ("check for updates")
Runs in any Inception project: at every Housekeeping (quietly), and whenever the owner says **"check for updates"**.
1. **Cheap check first:** read https://raw.githubusercontent.com/MattMartin650/inception-core/main/VERSION.md (a web fetch; no sign-in needed). It lists the latest version of each Core skill. Compare with the version in the header of each installed Core skill (the "Core skill, Inception alpha …" line at the top of each one). Skills that didn't change keep their older version number.
2. **Same:** say nothing at Housekeeping; "You're up to date" if they asked.
3. **Newer:** tell them in plain words what changed (the "What's new" part of VERSION.md) and which skills change. Then update them **with an Update card** (no downloading or deleting):
   - a. Get each changed skill's exact new text from https://raw.githubusercontent.com/MattMartin650/inception-core/main/core/<skill name>/SKILL.md with a tool that returns the file word for word (your code or shell tool, a download). Never retype it or use a summary: a web-page reader that summarizes isn't good enough.
   - b. If you have a skill-proposal tool (it shows the owner a card to save or update a skill), propose each changed skill as an update to their existing skill, with the full new text. Tell them: "Click **Update** on each card." Then go to step 4.
   - c. **Fallback** (no proposal tool, no card appears, or you couldn't get the exact text): give a direct download link for each new ZIP, https://github.com/MattMartin650/inception-core/raw/main/releases/<ZIP name>, then in the main window's left sidebar: **Plugins** → **⋯** next to each old skill → Delete → the black **Add** button (top right) → upload the new ZIPs, selecting them all at once. (The Plugins page inside Settings has no Add button.)
   - New versions load in the next new chat.
4. **After they confirm:** in the Inception project, update "Inception version installed" and the change log in `claude/my-changes.md` (elsewhere, ask them to say "updated to <version>" there). If the new version conflicts with one of their own rules, point it out and let them decide.
5. **Can't reach GitHub:** try once more, then use the backup releases folder linked in `claude/my-changes.md` if there is one; otherwise say so in one line and skip. Never guess a version.

## Starting a new module
A **module** is a project that does one specialized thing (the Inception project is the home base, not a module). When a topic will run long, has its own people, money or schedule, or keeps crowding out other work, suggest a new module (honest opinion first; they decide).
1. Name it: a full name and a short name.
2. Write its starting prompt in a code block: its lane (what it owns and doesn't), files to create, privacy rules, and what's already known (people, dates, open items). Its instructions must begin with the line `Part of Inception.`
3. With Claude in Chrome connected, do the setup yourself in claude.ai in their Chrome (commands-style-core rule 28): create the project, set its instructions, add its starting files, start the first chat with the starting prompt, then name and pin it. Without Chrome, the owner creates the project, pastes the instructions and the prompt, and names and pins the first chat.
4. Add it to the project list in `claude/my-changes.md` (from another project, give them the line to add in their Inception project).
5. Move the topic's notes to the new project; the old one keeps only a pointer.

## Changelog
- **alpha 1.10 (12/4/2026)**: "NC" / "NC <project>": start a fresh chat in any project the same way RS moves (Claude does it in Chrome: prompt, name, pin, unpin, link); suggested after updates, since new skill versions only load in new chats.
- **alpha 1.9 (12/4/2026)**: RS runs on its own as soon as the chat was compressed, with a one-line note; with Claude in Chrome connected, Claude moves to the new chat itself (new chat, prompt, name, pin new, unpin old, link); code blocks only as a fallback after a Chrome step fails.
- **alpha 1.6 (12/3/2026)**: the inbox check (HK and CE) always covers the whole inbox, every thread, with no date limit, and the report says how many threads were checked.
- **alpha 1.3 (12/1/2026)**: starting a new module: with Claude in Chrome connected, Claude creates the project, sets its instructions, starts the first chat and names and pins it.
- **alpha 1.2 (11/30/2026)**: RS is a numbered list of five steps and isn't finished until the new chat's prompt and name are in the reply; no daily limit on moving chats; later same-day chats are named "_v2", "_v3"; manuals point to skills instead of copying their rules; shared lists live in a shared Sheet; the update check no longer names a version in its own text.
- **alpha 1.1 (11/30/2026)**: inbox check suggests replies before archiving mail that needs or deserves one; chat names may add " V2", " V3" for a later chat the same day.
- **alpha 0.9 (11/29/2026)**: every RS ends with the move-chat prompt and the new chat's name in code blocks, never just an offer; chat names are the project's name or a shortened version plus YYYYMMDD, nothing else; reload this skill before every save and RS; the optional monthly ideas check-in at HK (nothing sent unless the owner picks it).
- **alpha 0.8 (11/25/2026)**: updates come as Update cards (exact text from GitHub, one click), with the ZIP download as the fallback; inbox check: no-value mail goes under Can delete, Can archive only for mail worth looking up later.
- **alpha 0.7 (11/25/2026)**: specialized projects are called "modules"; "Starting a new project" is now "Starting a new module".
- **alpha 0.6 (11/25/2026)**: update check reads the public inception-core repo on GitHub (live, no sign-in) instead of the Drive folder, with direct ZIP download links.
- **alpha 0.5 (11/23/2026)**: inbox check pulls the email label list first and names the exact label for each "Can archive" email; update check notes that unchanged skills keep their old version.
- **alpha 0.4 (11/9/2026)**: update check works in any project and at every Housekeeping, cheaply (versioned ZIP names first, the Handbook only when newer); the home project's manual is `my-changes.md`; manuals stay about two pages; backups reworded for any setup; saving-fails rule; paths made consistent.
- **alpha 0.3 (11/9/2026)**: renamed from `inception-saving`; to-do details, the full inbox check, CE.
- **alpha 0.2 (11/8/2026)**: "check for updates".
- **alpha 0.1 (11/8/2026)**: first version.
