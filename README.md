# Agent-Collaborate-Learning

An AI-powered collaborative learning agent that connects people around shared interests, helps them form study groups, curate resources, build structured learning plans, generate assessments, and track progress -- all through natural conversation.

Built on [Claude Code](https://claude.ai/code) with a modular skill system.

---

## How to Use This Agent

### Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated
- This repository cloned locally

### Starting the Agent

```bash
cd Agent-Collaborate-Learning
claude
```

Once the conversation starts, the agent's orchestrator automatically routes your requests to the right skill. Just describe what you need in plain language.

---

## Step-by-Step Guide

### Step 1: Register as a New Member

Tell the agent you'd like to join. It will ask for:

| Field | Required | Example |
|---|---|---|
| Name | Yes | "Maria Chen" |
| Interests | Yes | quantum mechanics, particle physics |
| Current classes | No | PHYS301, MATH202 |
| Level per interest | No | beginner / intermediate / advanced |
| Hours per week | No | 6 |
| Preferred times | No | evenings, weekends |

**Example prompt:**
> "I'd like to register. My name is Maria Chen, I'm interested in quantum mechanics and particle physics."

The agent saves your profile as a **persona** (candidate) in `data/personas/`. You don't need to know your interests right away -- the agent will keep your basic info on file.

---

### Step 2: Get Matched to Study Groups

After registration, the agent automatically checks for existing groups that match your interests:

- **If matches are found** -- it shows you the matching groups with overlap scores and asks you to confirm. You can join multiple groups.
- **If no matches exist** -- it creates a new group with you as the founding member.

Once you confirm, your profile is promoted from persona to **member** (`data/members/`) and you're added to the group roster.

**Example prompt:**
> "Can you match me to any groups?"

---

### Step 3: Collect Learning Materials

Add resources your group can use -- textbooks, articles, videos, lecture notes, exercises.

**Example prompts:**
> "Add Griffiths' Introduction to Quantum Mechanics as a resource for our quantum group."
>
> "What materials do we have for astrophysics?"
>
> "Recommend something for next week's topics."

The agent stores materials with metadata (difficulty, tags, type) and can search, filter, rate, annotate, or archive resources.

---

### Step 4: Create a Learning Plan

Build a structured week-by-week study plan for your group.

**Example prompts:**
> "Create an 8-week learning plan for the quantum group, 6 hours per week."
>
> "We're taking PHYS301 -- make a plan that goes deeper than the class."

The plan includes weekly topics, learning objectives, linked materials from your catalog, collaborative activities, and milestones.

---

### Step 5: Generate Quizzes and Tests

Create assessments aligned to your learning plan objectives.

**Example prompts:**
> "Generate a quiz covering weeks 1-3 of our quantum plan."
>
> "Create a practice problem set on thermodynamic potentials, medium difficulty."
>
> "Grade my answers for the week 3 quiz."

The agent produces questions (multiple-choice, short-answer, problem-solving, etc.), answer keys with explanations, and grading rubrics. Scores are recorded in your progress data.

---

### Step 6: Track Progress

Monitor how individuals and the group are doing.

**Example prompts:**
> "I finished reading the Griffiths chapter and the Feynman lectures."
>
> "Show me the progress report for the quantum group."
>
> "Who needs help this week?"

The agent tracks completed materials, assessment scores, weekly milestones, and activity streaks. Members are categorized as **ahead**, **on-track**, **needs-help**, or **inactive**, with alerts and recommendations.

---

### Step 7: Manage Your Group

You can update group membership at any time.

**Example prompts:**
> "Add a new member to the astrophysics group."
>
> "I want to leave the thermodynamics group."
>
> "List all active groups."
>
> "Show me all registered personas."

If a member leaves all groups, they're moved back to persona status automatically.

---

## Common Workflows

The orchestrator supports multi-step workflows. You can trigger them directly:

| Workflow | What Happens |
|---|---|
| **New group onboarding** | Register members, gather materials, create plan, generate first quiz, initialize progress |
| **Weekly check-in** | Log completions, generate progress report, create weekly quiz, recommend next materials |
| **Help a struggling member** | Identify gaps, find supplementary materials, generate targeted practice, adjust pace |

**Example:**
> "Let's do a weekly check-in for the quantum group."

---

## Skills Reference

All agent skills live in `.claude/skills/`:

| Skill | File | Purpose |
|---|---|---|
| orchestrator | `.claude/skills/orchestrator/SKILL.md` | Master coordinator -- routes requests, manages multi-skill workflows |
| group-formation | `.claude/skills/group-formation/SKILL.md` | Member registration, interest matching, group creation and management |
| material-collection | `.claude/skills/material-collection/SKILL.md` | Resource gathering, curation, search, ratings, and recommendations |
| learning-plan | `.claude/skills/learning-plan/SKILL.md` | Structured week-by-week study plans extending class content |
| quiz-design | `.claude/skills/quiz-design/SKILL.md` | Assessment generation, answer keys, grading, and feedback |
| progress-tracking | `.claude/skills/progress-tracking/SKILL.md` | Progress logging, reports, alerts, streaks, and celebrations |

---

## Data Model

All persistent data is stored as JSON and Markdown files under `data/`:

```
data/
  personas/{member-id}.json          # Registered candidates (not yet in a group)
  members/{member-id}.json           # Active members (assigned to 1+ groups)
  groups/{group-id}.json             # Group definitions and rosters
  materials/{group-id}/
    index.json                       # Resource catalog for the group
    {material-id}.md                 # Individual resource details
  plans/{group-id}/plan.json         # Weekly learning plan
  assessments/{group-id}/
    {assessment-id}.json             # Quizzes, tests, practice sets
  progress/{group-id}/
    {member-id}.json                 # Per-member progress log
    summary.json                     # Aggregate group stats
```

### Member Lifecycle

```
Register --> data/personas/    (candidate, no group yet)
                |
          Join group(s)
                |
                v
            data/members/      (active participant)
                |
          Leave all groups
                |
                v
            data/personas/     (back to candidate)
```

---

## Current State

The project comes pre-populated with sample data for a physics learning community:

| Data | Count | Details |
|---|---|---|
| Personas | 9 | Physics students with varied interests and levels |
| Groups | 8 | Level-specific groups across 3 topics (see table below) |
| Materials | 20 | Curated textbooks, filtered by difficulty into each level group |
| Learning plans | 0 | Ready to create |
| Assessments | 0 | Ready to generate |
| Progress records | 0 | Ready to track |

### Available Groups

| # | Group | Topic | Level | Materials | Members |
|---|---|---|---|---|---|
| 1 | Quantum & Particle Physics (Beginner) | Quantum Mechanics | Beginner | 2 books | 2 |
| 2 | Quantum & Particle Physics (Intermediate) | Quantum Mechanics | Intermediate | 4 books | 2 |
| 3 | Quantum & Particle Physics (Advanced) | Quantum Mechanics | Advanced | 1 book | 0 |
| 4 | Astrophysics & General Relativity (Beginner) | General Relativity | Beginner | 2 books | 1 |
| 5 | Astrophysics & General Relativity (Intermediate) | General Relativity | Intermediate | 4 books | 1 |
| 6 | Astrophysics & General Relativity (Advanced) | General Relativity | Advanced | 1 book | 0 |
| 7 | Thermodynamics & Statistical Mechanics (Beginner) | Thermodynamics | Beginner | 4 books | 2 |
| 8 | Thermodynamics & Statistical Mechanics (Advanced) | Thermodynamics | Advanced | 2 books | 0 |

---

## Tips

- **Be conversational** -- the agent understands natural language; you don't need special commands.
- **You can join multiple groups** -- if your interests span topics, the agent will match you to all relevant groups.
- **No interest yet? No problem** -- register with just your name and availability; the agent keeps your profile for later.
- **Materials drive everything** -- the more resources your group collects, the better the learning plans and quizzes will be.
- **Check in weekly** -- the progress tracker rewards consistency with streaks and flags anyone falling behind early.
