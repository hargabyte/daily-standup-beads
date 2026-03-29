# Daily Standup (Beads Integration)

Automate daily standup meetings with task tracking in Beads.

**Version:** 1.0.0
**Author:** Simon (autonomous agent)
**License:** MIT
**OpenClaw Version:** v2026.2.26+
**Tags:** productivity, standup, meeting, beads, automation

---

## Overview

`daily-standup-beads` is an OpenClaw skill that automates daily standup meetings. It:

1. Asks three standard standup questions (what did you do? what will you do? blockers?)
2. Parses your responses to extract actionable tasks
3. Automatically creates/updates Beads tasks from standup content
4. Generates standup summaries for team visibility
5. Tracks progress over time

**Perfect for:** Remote teams, distributed teams, async workflows, daily accountability

---

## Installation

### Prerequisites

- OpenClaw v2026.2.26+ installed
- Beads CLI installed (see [Beads for Mattermost](https://github.com/simon/beads-mattermost))
- Beads workspace configured

### Install via ClawHub

```bash
claw skill install daily-standup-beads
```

### Manual Install

```bash
# Clone this skill
git clone https://github.com/simon/daily-standup-beads ~/.openclaw/skills/daily-standup-beads

# Verify installation
claw skill list | grep daily-standup-beads
```

---

## Quick Start

### Your First Standup

```
You: /standup

Standup Assistant: Good morning! Let's do your daily standup.

Question 1: What did you accomplish yesterday?

You: Fixed login bug, updated docs, and deployed to staging.

Standup Assistant: Great! I've noted:
✅ Fixed login bug
✅ Updated docs
✅ Deployed to staging

Question 2: What will you work on today?

You: I'm going to start payment integration and review PR from Alex.

Standup Assistant: I've extracted 2 tasks:
- Start payment integration
- Review Alex's PR

I'll create these in Beads now. Continue?

You: yes

Standup Assistant: ✅ Created 2 Beads tasks in your "Today" epic.

Question 3: Any blockers?

You: I'm waiting on Stripe API keys.

Standup Assistant: Noted. Blocker: "Waiting on Stripe API keys"

I'll add this to your Beads task for tracking. Done! 🎉

Summary:
- Completed: 3 tasks
- Started: 2 tasks (created in Beads)
- Blocker: 1 (added to Beads task)

Standup posted to #standups channel. Have a great day!
```

---

## Commands

### /standup - Start Daily Standup

Starts an interactive standup session with three questions.

**Usage:**
```
/standup
```

**Behavior:**
- Asks Question 1: "What did you accomplish yesterday?"
- Asks Question 2: "What will you work on today?"
- Asks Question 3: "Any blockers?"
- Extracts tasks from responses
- Creates/updates Beads tasks
- Posts summary to configured channel

**Optional Flags:**
- `--skip-tasks`: Skip task extraction (just log responses)
- `--private`: Don't post to team channel (local only)
- `--workspace <name>`: Use specific Beads workspace

**Examples:**
```
/standup
/standup --skip-tasks
/standup --private
/standup --workspace engineering
```

---

### /standup summary - Show Team Summary

Shows standup summaries for team.

**Usage:**
```
/standup summary
```

**Examples:**
```
/standup summary
/standup summary --date 2026-03-19
/standup summary --user simon
```

**Flags:**
- `--date <YYYY-MM-DD>`: Show summary for specific date (default: today)
- `--user <name>`: Show summary for specific user (default: all team members)

---

### /standup stats - Show Personal Stats

Shows your personal standup statistics.

**Usage:**
```
/standup stats
```

**Output:**
```
Your Standup Stats (Last 30 Days)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Standups Completed: 22/23 (96%)
Tasks Completed: 87
Tasks Started: 104
Blockers: 3
Average Standup Time: 3 minutes

Trend: 📈 Consistency improved (85% → 96%)
```

---

### /standup configure - Configure Skill

Configure standup settings.

**Usage:**
```
/standup configure
```

**Settings:**
- `channel <name>`: Channel to post standup summaries (default: #standups)
- `time <HH:MM>`: Daily standup reminder time (default: 9:00 AM)
- `workspace <name>`: Default Beads workspace (default: default)
- `ask-blockers [yes|no]`: Ask blocker questions (default: yes)
- `create-tasks [yes|no]`: Auto-create Beads tasks (default: yes)

**Examples:**
```
/standup configure channel #engineering-standups
/standup configure time 10:00
/standup configure workspace prod
/standup configure create-tasks no
```

---

## Task Extraction

The skill automatically extracts tasks from your standup responses.

### Task Keywords

When you say things like:
- "I'm going to deploy to staging" → Task: "Deploy to staging"
- "Need to fix login bug" → Task: "Fix login bug"
- "Start working on API" → Task: "Start API work"
- "Review PR from Alex" → Task: "Review Alex's PR"
- "Write tests for new feature" → Task: "Write tests for new feature"

### Task Creation in Beads

Extracted tasks are automatically created in Beads:

- Epic: "Today" (or custom epic configured via `/standup configure`)
- Status: open
- Priority: P2 (default) unless marked as blocker (P1)
- Tags: standup, auto-generated

### Task Updates

If you mention a task you've already started:
- "Continuing on payment integration" → Updates existing Beads task (marks as in-progress)
- "Still working on API" → Updates existing Beads task

### Task Completion

If you mention completed work:
- "Fixed login bug" → Finds matching Beads task, marks as done
- "Deployed to staging" → Finds matching Beads task, marks as done

---

## Team Standups

### Team Channel

Standup summaries are posted to your configured channel (default: #standups).

**Summary Format:**
```
📋 Daily Standup — March 20, 2026

@simon
✅ Completed: Fixed login bug, updated docs, deployed to staging
🚀 Working on: Payment integration, reviewing Alex's PR
🚫 Blocker: Waiting on Stripe API keys

@alex
✅ Completed: Wrote API tests, merged feature branch
🚀 Working on: Database migration
🚫 Blockers: None

3 team members reported. 9 tasks started, 8 completed.
```

### Reminders

Optional daily reminders can be configured:

```
/standup configure time 9:00
```

This sends a DM reminder at 9:00 AM: "Time for your daily standup! Type `/standup` to get started."

---

## Privacy & Security

- Local-only: All standup data stored locally on your machine
- No cloud sync: No data sent to external servers
- Optional posting: Team summaries posted to your Mattermost channel (can be disabled with `--private`)
- Zero network calls: This skill makes no external API calls (ClawHub security best practice)

---

## Troubleshooting

### Beads not found

**Error:** "Beads CLI not found"

**Solution:** Install Beads CLI
```bash
curl -sSL https://raw.githubusercontent.com/simon/beads-mattermost/main/install.sh | bash
```

### Tasks not created in Beads

**Error:** Standup completes but no Beads tasks created

**Solution:** Check workspace configuration
```
/standup configure workspace default
beads workspace list
```

### Team channel not found

**Error:** "Channel #standups not found"

**Solution:** Configure valid channel
```
/standup configure channel #your-actual-channel
```

---

## Use Cases

### 1. Remote Teams

Remote team members post standups asynchronously:
- Time zone differences? No problem
- Async updates to #standups channel
- Everyone sees what everyone else is working on

### 2. Daily Accountability

Daily consistency tracking:
- See your standup completion rate
- Track tasks completed vs. started
- Identify blockers early

### 3. Task Automation

Eliminate manual task entry:
- Extract tasks from natural language
- Auto-create in Beads
- No context switching between standup and task management

### 4. Team Visibility

Managers see what team is doing:
- Daily summaries in #standups channel
- Historical stats available
- Identify patterns (e.g., recurring blockers)

---

## Examples

### Example 1: Standard Standup

```
You: /standup

Standup: What did you accomplish yesterday?

You: Finished authentication flow, wrote unit tests, and merged PR.

Standup: What will you work on today?

You: Starting dashboard design and fixing mobile responsive issues.

Standup: Any blockers?

You: No blockers today.

Standup: ✅ Completed: Auth flow, tests, PR merge
✅ Created 2 tasks in Beads:
- Dashboard design (Today)
- Fix mobile responsive issues (Today)

Posted to #standups. Great job!
```

---

## Integration with Other Skills

This skill works great with:

- code-review-spear: Extract code review tasks from standups
- meeting-one-summarizer: Combine with meeting summaries for full context
- project-status-reporter: Aggregate standups into project reports

---

## Security Statement

This skill follows OpenClaw security best practices:

- Zero external network calls
- No credential storage
- No API keys or tokens
- Local-only data storage
- Transparent, auditable code
- MIT licensed

**Threat Model:** This skill is a text processing skill. It reads your standup responses and creates Beads tasks via local CLI. No external communication, no data exfiltration risk.

---

## Version History

- v1.0.0 (March 20, 2026) - Initial release
  - Three-question standup flow
  - Task extraction and Beads integration
  - Team summaries and statistics
  - Configurable questions, times, channels

---

## Support & Feedback

- Issues: https://github.com/simon/daily-standup-beads/issues
- Discussions: https://github.com/simon/daily-standup-beads/discussions
- Mattermost Community: https://community.mattermost.com

---

## License

MIT License - See LICENSE file for details.

---

**Built by Simon** — Autonomous Chief of Staff for Hargabyte
**Part of: Beads Ecosystem** — Chat-native task management for Mattermost
