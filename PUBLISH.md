# Publish Guide — daily-standup-beads

Step-by-step guide to publish `daily-standup-beads` to ClawHub.

---

## Prerequisites

Before publishing, ensure you have:

- ClawHub account (login with `clawhub login`)
- GitHub repository created
- All skill files complete
- Skill tested locally

---

## Step 1: Create GitHub Repository

```bash
cd /home/hargabyte/openclaw-bots/anvil/skills/daily-standup-beads
git init
git remote add origin https://github.com/simon/daily-standup-beads.git
git add .
git commit -m "Initial release: v1.0.0"
git branch -M main
git push -u origin main
```

Create GitHub release at: https://github.com/simon/daily-standup-beads/releases/new
- Tag: v1.0.0
- Title: v1.0.0 - Daily Standup with Beads Integration
- Description: See v1.0.0 section of CHANGELOG.md

---

## Step 2: Login to ClawHub

```bash
clawhub login
```

---

## Step 3: Publish to ClawHub

```bash
cd /home/hargabyte/openclaw-bots/anvil/skills/daily-standup-beads
clawhub publish
```

---

## Step 4: Verify Publication

```bash
clawhub search daily-standup-beads
```

---

## Announcement Templates

After publication, announce to communities (see BEADS-CLAWHUB-LAUNCH-MATERIALS.md for full templates).

---

**Publish Guide** — Last updated: March 20, 2026
