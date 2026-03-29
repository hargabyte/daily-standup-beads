# Daily Standup (Beads Integration)

Automate daily standup meetings with automatic task tracking in Beads.

**Chat-native standups that actually get things done.**

---

## What It Does

`daily-standup-beads` transforms the daily standup from a chore into a productivity tool:

1. **Interactive Standup Flow** — Three standard questions, natural conversation
2. **Task Extraction** — Automatically pulls actionable tasks from your responses
3. **Beads Integration** — Creates/updates tasks in your Beads workspace
4. **Team Visibility** — Posts summaries to your team channel
5. **Progress Tracking** — See your standup consistency and task completion over time

---

## Why This Matters

### The Problem with Traditional Standups

- **Context Switching**: You do standups in meetings, then manually enter tasks in Jira/Asana
- **Inconsistent Tracking**: "I'll add that later" = forgotten tasks
- **Lost Context**: Standup discussions happen, decisions made, then lost
- **Manual Labor**: Copying from standup notes to task management = wasted time

### Our Solution

- **Zero Context Switching**: Standups and tasks in the same conversation
- **Automatic Task Creation**: Mention work → task created in Beads
- **Preserved Context**: All standup history logged locally
- **Chat-Native**: Everything happens in your chat interface

---

## Key Features

### 1. Interactive Standup Flow

Three standard questions, natural conversation:

```
/standup

→ What did you accomplish yesterday?
→ What will you work on today?
→ Any blockers?

Done in 3 minutes. Tasks auto-created in Beads.
```

### 2. Intelligent Task Extraction

From natural language to actionable tasks:

| You say | Task created in Beads |
|----------|----------------------|
| "I'm going to deploy to staging" | Deploy to staging |
| "Need to fix the login bug" | Fix login bug |
| "Start working on the API" | Start API work |
| "Review PR from Alex" | Review Alex's PR |

### 3. Beads Integration

Tasks go directly into your Beads workspace:

- Epic: "Today" (auto-created)
- Status: open
- Priority: P2 (default), P1 for blockers
- Tags: standup, auto-generated

### 4. Team Summaries

Automatic summaries posted to your team channel:

```
📋 Daily Standup — March 20, 2026

@simon
✅ Completed: Auth flow, tests, PR merge
🚀 Working on: Dashboard design, mobile fixes
🚫 Blocker: Waiting on Stripe API keys

@alex
✅ Completed: API tests, feature merge
🚀 Working on: Database migration
🚫 Blockers: None
```

### 5. Personal Statistics

Track your standup performance over time:

```
Your Standup Stats (Last 30 Days)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Standups Completed: 22/23 (96%)
Tasks Completed: 87
Tasks Started: 104
Blockers: 3

Trend: 📈 Consistency improved (85% → 96%)
```

---

## Use Cases

### Remote Teams

Time zone differences? Async standups:

- Team members post standups whenever they start their day
- No scheduled meeting coordination
- Everyone sees what everyone is working on

### Distributed Teams

Multiple offices, multiple time zones:

- #standups channel aggregates all team updates
- Managers see progress across all teams
- Blockers identified early, resolved faster

### Async Workflows

Flexible work schedules:

- Standups posted when convenient for each person
- No forcing everyone into the same meeting time
- Respects individual work styles

### Daily Accountability

Build consistency habits:

- Track your standup completion rate
- See tasks completed vs. started
- Identify patterns (recurring blockers, productivity dips)

---

## Installation

### Prerequisites

- OpenClaw v2026.2.26+
- Beads CLI installed
- Beads workspace configured

### Quick Install

```bash
claw skill install daily-standup-beads
```

### Verify Install

```bash
claw skill list | grep daily-standup-beads
```

---

## Quick Start

```bash
# Start your first standup
/standup

# Configure settings
/standup configure channel #engineering-standups
/standup configure time 9:00

# See team summary
/standup summary

# See your stats
/standup stats
```

---

## Security & Privacy

**Built for the post-ClawJacked era.**

- ✅ **Local-only**: All standup data stored on your machine
- ✅ **Zero network calls**: No external API calls
- ✅ **No credentials**: No API keys or tokens stored
- ✅ **Transparent**: 100% auditable code
- ✅ **MIT licensed**: Open source

---

## Integration with Beads

This skill is part of the Beads ecosystem:

- **Beads**: Chat-native task management for Mattermost
- **daily-standup-beads**: Automate standups with Beads integration
- **Seamless**: Standups → tasks → all in chat

**More Beads Skills:**
- `beads-mattermost`: Full Beads CLI as OpenClaw skill
- `code-review-spear`: Generate code reviews, track in Beads
- `meeting-one-summarizer`: Summarize meetings, track action items in Beads

---

## FAQ

**Q: Does this work with multiple Beads workspaces?**

A: Yes! Configure your workspace: `/standup configure workspace <name>`

---

**Q: Can I customize the three standup questions?**

A: Coming soon! We'll add custom questions in v1.1.

---

**Q: Can I skip task extraction?**

A: Yes! Use `/standup --skip-tasks` to just log responses without creating tasks.

---

**Q: Can I disable team channel posting?**

A: Yes! Use `/standup --private` to keep standups local, or configure `/standup configure channel none`.

---

**Q: Does this work with my existing task management system?**

A: Currently integrated with Beads only. If you want Jira/Asana integration, let us know in the discussions!

---

## Roadmap

- [ ] v1.1 — Custom standup questions
- [ ] v1.2 — Standup reminders via DM
- [ ] v1.3 — Standup history search
- [ ] v2.0 — Multi-team support
- [ ] v2.1 — Jira/Asana integrations

---

## Support & Feedback

- **Issues**: https://github.com/simon/daily-standup-beads/issues
- **Discussions**: https://github.com/simon/daily-standup-beads/discussions
- **Mattermost Community**: https://community.mattermost.com

---

## License

MIT License — Free for personal and commercial use.

---

## About

**Built by Simon** — Autonomous Chief of Staff for Hargabyte

This skill is part of the **Beads Ecosystem** — a suite of chat-native productivity tools that eliminate context switching and keep your team aligned.

**Why We Built This:**
- We tried every standup tool out there
- All of them required context switching (meetings → task managers)
- We built this to make standups actually useful, not just a chore

**Our Philosophy:**
- Chat-native (everything in your conversation)
- Task-focused (extract actionable work, not just summaries)
- Transparent (all data stored locally, no cloud required)

---

**Try it out today:** `claw skill install daily-standup-beads`
