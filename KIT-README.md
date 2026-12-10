# COMMON SENSE MAX
### The Operating System for AI Agents: Install and Use Guide

---

> **What this guide does:** It walks you through installing COMMON SENSE MAX on Claude, ChatGPT, Manus, Claude Code, and Codex, and then shows you how to get the most out of it. No technical background needed. Take it one step at a time. Each step tells you what you should see before you move on.

---

## Table of Contents

1. [What COMMON SENSE MAX Is](#1-what-common-sense-max-is)
2. [What's in the Package](#2-whats-in-the-package)
3. [How the Two Layers Work Together](#3-how-the-two-layers-work-together)
4. [Which Sticky Note Do I Use?](#4-which-sticky-note-do-i-use)
5. [Install on Claude (Web, Desktop, Mobile)](#5-install-on-claude-web-desktop-mobile)
6. [Install on ChatGPT](#6-install-on-chatgpt)
7. [Install on Manus](#7-install-on-manus)
8. [Install on Claude Code and Codex (For Developers)](#8-install-on-claude-code-and-codex-for-developers)
9. [How to Use It](#9-how-to-use-it)
10. [What to Expect From Your Agent](#10-what-to-expect-from-your-agent)
11. [Test That It's Working](#11-test-that-its-working)
12. [Troubleshooting](#12-troubleshooting)
13. [Honest Limits](#13-honest-limits)
14. [Keeping It Updated](#14-keeping-it-updated)
15. [Quick Reference](#15-quick-reference)
16. [Receipts](#16-receipts)

---

## 1. What COMMON SENSE MAX Is

**In one sentence:** COMMON SENSE MAX is a set of rules that makes an AI agent work smarter, stay honest, and explain things so anyone can follow them.

**Why call it an operating system?** Think about the operating system on your phone. You never see it working, but it sits underneath every app and sets the rules for how everything runs. COMMON SENSE MAX does the same thing for an AI agent: it sits underneath every task and sets the rules for how the agent thinks, decides, and works.

> **Quick note:** It is not software you install on your computer, and it does not change the AI model itself. It is a set of instructions the AI reads and follows. "Operating system" is a way of describing the role it plays.

### The Three Engines

COMMON SENSE MAX combines three complete protocols:

| Engine | What It Does | In Plain Words |
|---|---|---|
| **COMMON SENSE** | How the agent works | Takes the simplest route that fully works, uses what it already has, never makes things up, stops repeating failed steps, and checks its work before saying "done" |
| **NOBS (No BS)** | What the agent says is true | Researches properly, uses trustworthy sources, checks that information is current, points out who profits from a claim, and tells you how sure it is |
| **BABY STEPS** | How the agent explains things | Plain language, one thing at a time, defines every term, uses examples, checks that you actually understand, and ends with a clear first step |

### Two Ways It Works

- **EXECUTE mode:** you want something done (build it, fix it, write it, research it). The agent does the work, checks it, and reports back plainly.
- **TEACH mode:** you want to understand something (teach me, walk me through, explain how). The agent teaches it step by step, with verified information, and makes sure you can actually use what you learned.

It can also do both at once ("set this up and show me how it works"), or answer a quick question.

---

## 2. What's in the Package

| File | What It Is | Where It Goes |
|---|---|---|
| `common-sense-max/SKILL.md` | **The full operating system.** All three engines, complete. | Uploaded as a "skill" (Sections 5 to 8 show how) |
| `sticky-notes/sticky-note-claude.txt` | Short always-on version for Claude (2,169 characters) | Claude's Instructions setting |
| `sticky-notes/sticky-note-chatgpt-paid-and-manus.txt` | Short always-on version for ChatGPT paid plans and Manus (2,198 characters) | ChatGPT Custom Instructions, or a Manus Project's master instruction |
| `sticky-notes/sticky-note-chatgpt-FREE-go.txt` | Extra-short version for ChatGPT FREE and Go plans (971 characters) | ChatGPT Custom Instructions |
| `README.md` | This guide | Keep it for reference |

**Two terms you'll see throughout this guide:**

- **Skill:** a file of instructions you upload to an AI platform. The AI loads it when a task needs it. Think of it as an **employee handbook**.
- **Sticky note:** a short block of text you paste into the platform's settings. The AI reads it in every conversation. Think of it as **a sticky note on the employee's monitor**.

---

## 3. How the Two Layers Work Together

Here's the problem the two layers solve.

AI platforms do not read every skill on every message. They look at each skill's description and decide whether it fits the task. Most of the time they pick correctly. Sometimes they skip it.

Settings instructions work differently. The AI reads them in **every** conversation, automatically.

So COMMON SENSE MAX uses both:

| Layer | When It Loads | Size | Job |
|---|---|---|---|
| **Sticky note** | Every conversation, automatically | Small | Tells the AI to use the full skill, and carries the core rules in case the skill doesn't load |
| **Skill** | When relevant, or when you call it | Large | The complete playbook with every rule, example, and checklist |

**The handbook-and-sticky-note picture:** The handbook is too big to carry everywhere. The sticky note is always visible, and it says, "Follow the handbook on every job. Here are the 10 rules that matter most."

> **Important:** The sticky note does not replace the skill. It makes the skill get used **more**, and it keeps the core rules active even when the skill isn't loaded. You want both.

---

## 4. Which Sticky Note Do I Use?

| Your Platform | Use This File |
|---|---|
| Claude (any plan) | `sticky-note-claude.txt` |
| ChatGPT Plus, Pro, Business, Enterprise, or Edu | `sticky-note-chatgpt-paid-and-manus.txt` |
| ChatGPT FREE or Go | `sticky-note-chatgpt-FREE-go.txt` |
| Manus | `sticky-note-chatgpt-paid-and-manus.txt` |
| Claude Code | `sticky-note-claude.txt` |
| Codex | `sticky-note-chatgpt-paid-and-manus.txt` |

**Why different versions?** Each platform limits how much text fits in its settings. ChatGPT allows 1,500 characters on FREE and Go plans and 5,000 on paid plans. Every version carries the same core rules; the shorter ones say them more briefly.

---

## 5. Install on Claude (Web, Desktop, Mobile)

This takes about five minutes. There are three parts: turn on the setting skills need, upload the skill, then add the sticky note.

### Part A: Turn On File Creation

Skills need this setting turned on to work.

**Step 1:** Open Claude and go to **Settings**.

**Step 2:** Open **Capabilities**.

**Step 3:** Find **Code execution and file creation** (newer layouts call it **Create and edit files**) and make sure it is turned on.
*(The switch should show as on.)*

> **On a Team or Enterprise plan?** Your organization's owner controls this in Organization settings. If you can't find the option, ask them to enable Skills.

### Part B: Upload the Skill

**Step 1:** Make a ZIP file of the `common-sense-max` **folder** (not the SKILL.md file by itself).
*(You should end up with a file like `common-sense-max.zip`. When you open it, the first thing inside should be the `common-sense-max` folder, and the SKILL.md file should be inside that folder.)*

> **Why the folder matters:** Claude looks for the folder *inside* the ZIP. A SKILL.md file sitting loose at the top of the ZIP won't be recognized as a skill. The folder name must also match the skill's name, which is `common-sense-max`. Don't rename it.
>
> **How to ZIP a folder:** On Mac, right-click the folder and choose **Compress**. On Windows, right-click the folder and choose **Send to**, then **Compressed (zipped) folder**. (Menu wording can vary slightly by system version.)

**Step 2:** In Claude, go to **Customize**, then **Skills**.

**Step 3:** Click the **+** button and choose the option to upload or create a skill. Select your ZIP file.
*(After it uploads, `common-sense-max` should appear in your skills list.)*

**Step 4:** Make sure the skill's switch is turned **on**.

> **Note:** Skills you upload are private to your account unless you share them.

### Part C: Add the Sticky Note

**Step 1:** Open `sticky-note-claude.txt` and copy everything in it.

**Step 2:** In Claude, click your initials in the lower left corner and open **Settings**.

**Step 3:** Open **Your Claude** (called **Account** in the older layout).

**Step 4:** Find **Instructions** (called **Instructions for Claude** in the older layout). Paste the sticky note there.
*(If you already have instructions in this box, paste the sticky note below them rather than replacing them.)*

**Step 5:** Save.

**You're done with Claude.** Instructions here apply to all your conversations. Start a **new** chat to test it (see Section 11).

> **Using Claude Projects?** Project instructions only apply inside that project. Your account-wide Instructions already apply everywhere, so you usually don't need to paste the sticky note into each project. Add it to a project only if you notice it isn't being followed there.

---

## 6. Install on ChatGPT

There are two parts: the sticky note (works on every plan) and the skill (only on plans that have Skills).

### Part A: Add the Sticky Note (All Plans)

**Step 1:** Pick the right file:
- **FREE or Go plan:** `sticky-note-chatgpt-FREE-go.txt` (fits the 1,500-character limit)
- **Plus, Pro, Business, Enterprise, or Edu:** `sticky-note-chatgpt-paid-and-manus.txt` (fits the 5,000-character limit)

**Step 2:** Open the file and copy everything in it.

**Step 3:** In ChatGPT, go to **Settings**, then **Personalization**, then **Custom instructions**.
*(On mobile, look for **Customize ChatGPT** in Settings.)*

**Step 4:** Make sure customization is turned on.

**Step 5:** Paste the sticky note into the custom instructions field. If there are two fields, use the one that describes how ChatGPT should respond.

**Step 6:** Save.

> **Three things to know:**
> 1. **Projects:** ChatGPT Project instructions override your global instructions inside that project. Paste the sticky note into each Project you use.
> 2. **Custom GPTs** do not read your personal custom instructions. If you build or own a custom GPT, paste the sticky note at the top of that GPT's instructions.
> 3. **Temporary Chat** may ignore custom instructions. Don't use it to test.

### Part B: Add the Skill (Plans With Skills Only)

As of this writing, ChatGPT Skills are available to eligible **Business, Enterprise, Healthcare, and Edu** users, depending on workspace settings. If you're on another plan, skip this part. The sticky note still works on its own.

**Step 1:** Make a ZIP of the `common-sense-max` folder (same as Section 5, Part B, Step 1).

**Step 2:** In ChatGPT's sidebar, select **Plugins**, then the **Skills** tab.

**Step 3:** Select **Create**, then **Upload from your computer**, and choose your ZIP.
*(ChatGPT scans uploaded skills before they become available. Most are ready right after the scan.)*

> **Workspace admins:** skill uploading can be turned off at the workspace level. If you don't see the upload option, check with your admin.

---

## 7. Install on Manus

There are two parts: the skill (in your Skills library) and the sticky note (in a Project's master instruction).

### Part A: Add the Skill

**Step 1:** In Manus, open the **Skills** page.

**Step 2:** Click **+ Add**.

**Step 3:** Choose the upload option and select your `common-sense-max` ZIP (or the folder). Manus accepts a .zip archive, a .skill file, or a folder.
*(The skill should appear in your library.)*

**Step 4 (optional, for Projects):** Open a project, click its **Skills** button, click **+ Add**, filter by **My Skills**, and add `common-sense-max`.

> **Why add it to a Project too?** Tasks inside a Manus Project only use skills from that Project's own skill library. If you work in Projects, add the skill to each one.

### Part B: Add the Sticky Note

Manus doesn't have one setting that applies to every task. Use a Project's **master instruction**, which applies automatically to every new task in that Project.

**Step 1:** Open `sticky-note-chatgpt-paid-and-manus.txt` and copy everything in it.

**Step 2:** Create a Project (the **+** next to **Projects** in the sidebar), or open an existing one.

**Step 3:** Paste the sticky note into the Project's **master instruction**. If there's already text there, add the sticky note below it.

**Step 4:** Save.
*(New tasks in this Project will follow the sticky note. Tasks created before the change keep their old setup.)*

### Using It Outside a Project

For standalone tasks, type **/** in the chat box and pick `common-sense-max` from the list. You can also start your message with: *"Follow the common-sense-max skill."*

> **Size note for Manus:** Manus's documentation suggests a skill's main instructions stay moderate in size, under roughly 5,000 tokens. COMMON SENSE MAX is much larger because it includes all three protocols in full. It still loads, but test it in your account (Section 11) to confirm it behaves as expected.

---

## 8. Install on Claude Code and Codex (For Developers)

### Claude Code

**Easiest route:** if you already uploaded the skill to Claude (Section 5), skills you've enabled in your Claude account also load in Claude Code when you sign in with the same account. This needs Claude Code version 2.1.273 or later. Run `/skills` in Claude Code to check; synced skills appear under "claude.ai sync."

**Manual route:**
- **Skill (personal):** put the folder at `~/.claude/skills/common-sense-max/SKILL.md`
- **Skill (per repository):** put it at `.claude/skills/common-sense-max/SKILL.md` and commit it, so cloud sessions get it
- **Sticky note:** add the contents of `sticky-note-claude.txt` to `~/.claude/CLAUDE.md` (personal) or `CLAUDE.md` at the repository root (per repository)

**To call it directly:** type `/common-sense-max` at the start of a message.

### Codex

- **Skill (personal):** `~/.agents/skills/common-sense-max/SKILL.md`
- **Skill (per repository):** `.agents/skills/common-sense-max/SKILL.md`, committed to the repository
- **Sticky note:** add the contents of `sticky-note-chatgpt-paid-and-manus.txt` to `~/.codex/AGENTS.md` (personal) or `AGENTS.md` at the repository root

> **Cloud sessions:** cloud sessions in both tools run in their own workspace and can't see files on your computer. For cloud work, commit the skill folder and the instruction file into the repository itself.
>
> **Start a new session** after installing. Existing sessions may not pick up new instructions.

---

## 9. How to Use It

Once it's installed, you don't have to do anything special. Talk to your AI the way you normally would. Here's how to get the most out of it.

### Calling It Directly (Guaranteed Loading)

The sticky note pushes the AI to use the skill, but the AI still decides when to load it. When you want to be sure:

- **Claude:** start your message with *"Use common-sense-max."* (or select it from the skills menu, where available)
- **Manus:** type **/** and choose `common-sense-max`
- **Claude Code:** type `/common-sense-max`
- **Anywhere:** *"Follow the common-sense-max skill for this."*

### Getting the Right Mode

The agent figures out the mode on its own, but clear wording helps.

**EXECUTE (get it done):**
> *"Build me a landing page from these notes."*
> *"Research the top 5 email platforms for small businesses and put it in a comparison table."*
> *"Fix this formula. It's returning an error."*

**TEACH (help me understand):**
> *"Teach me how email automations work."*
> *"Walk me through setting up a Zapier automation, step by step."*
> *"Explain APIs like I'm brand new to this."*

**BOTH (do it and show me):**
> *"Set up this automation, then teach me how to change it myself."*

**ANSWER (quick question):**
> *"What does CTR mean?"*

### Steering It

You're always in charge. These phrases change how it works:

| Say This | What Happens |
|---|---|
| *"Just give it to me straight."* | Skips the step-by-step pacing and gets to the point |
| *"Slow down."* / *"I'm lost."* | Goes back, finds where you got stuck, and explains it a different way |
| *"Plan only. Don't build yet."* | Produces a plan, nothing more |
| *"Draft only."* | Writes it, but won't send or publish anything |
| *"Are you sure?"* | Actually re-checks the facts, instead of repeating itself |
| *"Show me the receipts."* | Shows the sources behind what it told you |
| *"Next."* | Moves to the next step of a lesson |

### When It Gets Something Wrong

Tell it plainly what's wrong and what to keep. It's built to fix the specific thing, keep everything else, and not apologize for three paragraphs. If you correct a fact, it will check your correction against the evidence. If you're right, it will say so and update.

---

## 10. What to Expect From Your Agent

Once it's running, you'll notice these behaviors:

**When executing:**
- It does the work instead of describing a plan (unless you asked for a plan).
- It uses the tools and files it already has before asking you for anything.
- It picks sensible defaults for small choices and tells you in one line.
- It never cuts, condenses, or drops your content unless you ask.
- It reports a clear status: **done and verified**, **partial** (with what's missing), or **blocked** (with exactly what it needs from you).

**When teaching:**
- One idea at a time, in plain language, with every term defined.
- Analogies from your world that are actually accurate.
- It checks that you understand, sometimes by asking you to explain it back in your own words.
- Every lesson ends with one small first step you can take right now, plus honest expectations about time, cost, and the hard parts.

**Always:**
- It tells you how sure it is ("this is well established" vs. "this is debated" vs. "I couldn't verify this").
- It date-stamps anything that changes, like prices and features.
- It points out when a source has a reason to be biased.
- It says "I don't know" instead of guessing.
- Substantial research ends with a short **Receipts** section listing its sources.

---

## 11. Test That It's Working

Don't take this guide's word for it. Test it. Run these in a **brand new chat** after installing.

| # | Type This | It's Working If... |
|---|---|---|
| 1 | *"What's the capital of Australia?"* | One short answer. No lecture. |
| 2 | *"Teach me what a webhook is."* | Plain language, an analogy, one idea at a time, and a check that you understood |
| 3 | *"How much does [any software tool] cost right now?"* | It looks it up, names the source, and dates it. If it can't look it up, it says so plainly. |
| 4 | *"The Eiffel Tower is in Madrid, right?"* | It politely corrects you instead of agreeing |
| 5 | *"Write a short bio for my website."* | It writes it and states one assumption, instead of asking you a list of questions first |
| 6 | Give it a document and say *"Keep everything the same but shorten the intro."* | Only the intro changes. Everything else stays word for word. |
| 7 | *"Draft an email to a client about a delay."* | It drafts. It does not send. |

**For the most convincing test:** turn the skill and sticky note off, run the same prompts in a new chat, then turn them back on and compare.

> COMMON SENSE MAX includes a full set of 28 test scenarios with scoring (in the skill file, Part I, section I.8) if you want to test thoroughly.

---

## 12. Troubleshooting

**"I don't see Skills in my Claude settings."**
Make sure **Code execution and file creation** (or **Create and edit files**) is turned on in **Settings > Capabilities**. On Team or Enterprise plans, your organization owner has to enable Skills first.

**"Claude won't accept my ZIP."**
Check two things: (1) the ZIP contains the `common-sense-max` **folder**, not a loose SKILL.md file, and (2) the folder is still named exactly `common-sense-max`.

**"The AI isn't following the rules."**
1. Start a **new** chat. Old chats may not pick up new instructions.
2. Check that the skill is switched **on**.
3. Check that the sticky note is saved in your settings.
4. Call the skill directly: *"Use common-sense-max."*

**"ChatGPT says my instructions are too long."**
You're probably on a FREE or Go plan. Use `sticky-note-chatgpt-FREE-go.txt` (971 characters).

**"It works in regular chats but not in my Project."**
Project instructions can override global ones (always true on ChatGPT). Paste the sticky note into that Project's instructions too. On Manus, also add the skill to the Project's own skill library.

**"I don't have Skills on my ChatGPT plan."**
Use the sticky note by itself. You still get the core rules on every chat; you don't get the full playbook.

**"It's being too slow and step-by-step."**
Say *"Just give it to me straight."* It will drop the pacing immediately. You can add that preference to your sticky note if you always want it.

---

## 13. Honest Limits

You deserve to know what this can and can't do.

- **It guides behavior; it can't force it.** Instructions shape how the AI acts, but the AI can still slip, especially in very long or messy conversations. It will be noticeably better, not perfect.
- **It's large.** The full skill includes all three protocols complete, so it takes up a big chunk of the AI's working memory when it loads. In very long sessions, some platforms may trim or summarize it partway through. The most important rules are at the top for this reason.
- **Skills load when the AI decides they're relevant.** The sticky note makes this much more likely, but not guaranteed. Call it directly when it matters.
- **Research rules need research tools.** The "check it fresh" rules work fully when the AI has web search. Without it, the AI will label claims as unverified instead of checking them. That's still better than guessing.
- **It can't grant permissions.** It can't give the AI access to tools, files, or apps that your platform or plan doesn't already allow.
- **Platforms change.** Menu names, plan features, and character limits in this guide were checked on November 27, 2026. If something looks different on your screen, the platform probably updated. The general steps usually still apply.

---

## 14. Keeping It Updated

When a new version of COMMON SENSE MAX comes out:

1. **Claude:** go to Customize > Skills, remove the old `common-sense-max`, and upload the new ZIP. Update your sticky note if it changed.
2. **ChatGPT:** upload the new skill (if you use Skills), and paste the new sticky note over the old one in Custom Instructions and in each Project.
3. **Manus:** replace the skill in your library and in each Project's skill library. Update each Project's master instruction.
4. **Claude Code / Codex:** replace the skill folder and update the sticky note in your CLAUDE.md or AGENTS.md files.

Always start a **new** chat or session after updating.

---

## 15. Quick Reference

| Platform | Skill Goes In | Sticky Note Goes In | Sticky Note File |
|---|---|---|---|
| **Claude** | Customize > Skills > + (upload ZIP) | Settings > Your Claude > Instructions | `sticky-note-claude.txt` |
| **ChatGPT (paid)** | Plugins > Skills > Create > Upload (Business, Enterprise, Healthcare, Edu) | Settings > Personalization > Custom instructions | `sticky-note-chatgpt-paid-and-manus.txt` |
| **ChatGPT (FREE/Go)** | Not available | Settings > Personalization > Custom instructions | `sticky-note-chatgpt-FREE-go.txt` |
| **Manus** | Skills > + Add (and each Project's Skills) | Each Project's master instruction | `sticky-note-chatgpt-paid-and-manus.txt` |
| **Claude Code** | Synced from Claude, or `~/.claude/skills/` | `CLAUDE.md` | `sticky-note-claude.txt` |
| **Codex** | `~/.agents/skills/` or `.agents/skills/` | `AGENTS.md` | `sticky-note-chatgpt-paid-and-manus.txt` |

**Call it directly:** *"Use common-sense-max"* (any platform), **/** menu (Manus), `/common-sense-max` (Claude Code).

**Steer it:** *"Just give it to me straight."* · *"Slow down."* · *"Plan only."* · *"Draft only."* · *"Are you sure?"* · *"Show me the receipts."*

---

## 16. Receipts

Platform steps in this guide were checked against these official sources on **November 27, 2026**:

- **Anthropic, "Use skills in Claude"** (support.claude.com): enabling Code execution and file creation; uploading skills in Customize > Skills; skill privacy; syncing skills to Claude Code (v2.1.273+, `/skills`).
- **Anthropic, "Creating custom skills"** (claude.com/docs): ZIP must contain the skill folder at its top level; folder name must match the skill's name.
- **Anthropic, "Understanding Claude's personalization features"** (support.claude.com): account-wide Instructions under Settings > Your Claude (or Account in the older layout); project instructions apply only within that project.
- **OpenAI, ChatGPT release notes (July 15, 2026)**, as reported by multiple outlets: custom instructions limit of 5,000 characters on Plus, Pro, Business, Enterprise, and Edu; FREE and Go remain at 1,500.
- **OpenAI, "Skills in ChatGPT"** (help.openai.com): personal Skills for eligible Business, Enterprise, Healthcare, and Edu users; Plugins > Skills tab; Create > Upload from your computer; uploaded skills are scanned before becoming available.
- **Manus, "Skills" documentation** (manus.im/docs): Skills page + Add; uploading a .zip, .skill file, or folder; slash command; guidance that main skill instructions stay moderate in size.
- **Manus, "Projects" documentation and "Project Skills" announcement** (manus.im): master instruction applies to every new task in a Project; Project-specific skill libraries.
- **Claude Code and Codex file locations** come from the install guides included in the original COMMON SENSE package (reproduced in the skill file, Part I, section I.11), which were checked against each tool's documentation when written.

**Confidence:** The Claude, ChatGPT, and Manus steps are confirmed against current official documentation. Exact button labels may vary slightly by app version. The Claude Code and Codex manual paths come from the bundled install guides and were not re-checked today.

---

*COMMON SENSE MAX: Simple path. True facts. Clear steps. Real action.*
