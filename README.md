# Agent-Collaborate-Learning

An AI-powered collaborative learning agent that connects people around shared academic interests, helps them form study groups, curate resources, build structured learning plans, generate assessments, and track progress -- all through natural conversation.

Built on [Claude Code](https://claude.ai/code) with a modular skill system.

---

## Table of Contents

- [Software Guide](#software-guide)
  - [Prerequisites](#prerequisites)
  - [Installation & Setup](#installation--setup)
  - [Running the Agent](#running-the-agent)
  - [Environments](#environments)
  - [Project File Structure](#project-file-structure)
  - [Configuration](#configuration)
  - [Updating & Version Control](#updating--version-control)
- [Quick Start](#quick-start)
- [Architecture Overview](#architecture-overview)
- [User Manual](#user-manual)
  - [1. Registering as a New Member](#1-registering-as-a-new-member)
  - [2. Browsing & Joining Groups](#2-browsing--joining-groups)
  - [3. Collecting Learning Materials](#3-collecting-learning-materials)
  - [4. Creating a Learning Plan](#4-creating-a-learning-plan)
  - [5. Generating Quizzes & Assessments](#5-generating-quizzes--assessments)
  - [6. Tracking Progress](#6-tracking-progress)
  - [7. Managing Groups & Members](#7-managing-groups--members)
- [Common Workflows](#common-workflows)
- [Prompting Guide](#prompting-guide)
- [Data Model Reference](#data-model-reference)
- [Current Pre-Populated Data](#current-pre-populated-data)
- [Troubleshooting](#troubleshooting)

---

## Software Guide

This project has **no traditional code dependencies** -- no `package.json`, `requirements.txt`, `Dockerfile`, or build scripts. It is an AI agent built entirely on Claude Code's skill system. All you need is Claude Code and a terminal.

### Prerequisites

#### Required software

| Software | Version | How to install | Purpose |
|---|---|---|---|
| **Node.js** | >= 18 | [nodejs.org](https://nodejs.org/) or `nvm install 18` | Runtime for Claude Code CLI |
| **Claude Code CLI** | Latest | `npm install -g @anthropic-ai/claude-code` | The AI agent runtime |
| **Git** | Any recent | [git-scm.com](https://git-scm.com/) or your system package manager | Version control for group data |

#### Required accounts

| Account | How to get it | Purpose |
|---|---|---|
| **Anthropic API key** | Sign up at [console.anthropic.com](https://console.anthropic.com/) | Powers the AI agent |

Set your API key via environment variable:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

Or add it to your shell profile (`~/.bashrc`, `~/.zshrc`) for persistence:

```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-..."' >> ~/.bashrc
source ~/.bashrc
```

Alternatively, Claude Code supports built-in authentication -- run `claude` and follow the login prompts.

#### Supported platforms

| Platform | Shell | Status |
|---|---|---|
| **macOS** | Bash / Zsh | Fully supported |
| **Linux** (Ubuntu, Debian, etc.) | Bash / Zsh | Fully supported |
| **Windows** | WSL (Windows Subsystem for Linux) | Supported via WSL |
| **Windows** | PowerShell / CMD | Not supported natively -- use WSL |

### Installation & Setup

#### Step 1: Install Node.js (if not installed)

```bash
# Check if Node.js is installed
node --version    # Should be >= 18

# If not installed, use nvm (recommended):
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install 18
```

#### Step 2: Install Claude Code CLI

```bash
npm install -g @anthropic-ai/claude-code

# Verify installation
claude --version
```

#### Step 3: Clone the repository

```bash
git clone <repository-url>
cd Agent-Collaborate-Learning
```

#### Step 4: Verify the project structure

```bash
# Check skills are present
ls .claude/skills/
# Expected: group-formation/  learning-plan/  material-collection/
#           orchestrator/      progress-tracking/  quiz-design/

# Check data directories
ls data/
# Expected: assessments/  groups/  materials/  members/  personas/
#           plans/  progress/
```

If any data directories are missing, the agent creates them automatically when needed. You can also create them manually:

```bash
mkdir -p data/{personas,members,groups,materials,plans,assessments,progress}
```

### Running the Agent

#### Start a session

```bash
cd Agent-Collaborate-Learning
claude
```

That's it. Claude Code automatically:
1. Reads `.claude/settings.json` for configuration and permissions
2. Loads all skills from `.claude/skills/`
3. The orchestrator skill activates and routes your requests

#### What you'll see

```
$ claude

╭──────────────────────────────────────╮
│ Claude Code                          │
│                                      │
│ /help for help                       │
╰──────────────────────────────────────╯

>  Type your message here...
```

Start typing naturally. For example:
```
> Hi, I'd like to register as a new member.
```

#### End a session

Press `Ctrl+C` or type `/exit`. Your data is saved in `data/` -- all JSON and Markdown files persist between sessions.

#### Resume later

Just run `claude` again from the project directory. The agent reads the latest data files on every request, so all groups, members, materials, and progress are available immediately.

### Environments

#### CLI (Terminal)

The primary way to run the agent:

```bash
claude
```

#### VS Code Extension

If you use VS Code, install the [Claude Code extension](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code):

1. Open the `Agent-Collaborate-Learning` folder in VS Code
2. Open the Claude Code panel (sidebar or `Ctrl+Shift+P` → "Claude Code")
3. The agent loads the same skills and data automatically

#### JetBrains IDEs

Claude Code also has a JetBrains plugin -- open the project folder and use the Claude Code tool window.

#### Web (claude.ai/code)

You can use Claude Code via the web at [claude.ai/code](https://claude.ai/code) with this repository connected.

### Project File Structure

```
Agent-Collaborate-Learning/
│
├── .claude/                        # Agent configuration (DO NOT DELETE)
│   ├── settings.json               # Permissions, hooks, and tool access rules
│   └── skills/                     # Modular agent skills (the agent's "brain")
│       ├── orchestrator/SKILL.md   # Routes requests to the right skill
│       ├── group-formation/SKILL.md
│       ├── material-collection/SKILL.md
│       ├── learning-plan/SKILL.md
│       ├── quiz-design/SKILL.md
│       └── progress-tracking/SKILL.md
│
├── data/                           # All persistent data (JSON + Markdown)
│   ├── personas/                   # Registered candidates (not yet in a group)
│   │   └── {member-id}.json
│   ├── members/                    # Active members (in 1+ groups)
│   │   └── {member-id}.json
│   ├── groups/                     # Group definitions with schedules
│   │   └── {group-id}.json
│   ├── materials/                  # Learning resources per group
│   │   └── {group-id}/
│   │       ├── index.json          # Catalog of all resources
│   │       └── {material-id}.md    # Individual resource details
│   ├── plans/                      # Week-by-week learning plans
│   │   └── {group-id}/plan.json
│   ├── assessments/                # Quizzes and tests
│   │   └── {group-id}/{assessment-id}.json
│   └── progress/                   # Progress tracking
│       └── {group-id}/
│           ├── {member-id}.json    # Per-member progress
│           └── summary.json        # Group aggregate stats
│
└── README.md                       # This file
```

**Key points:**
- `.claude/skills/` contains the agent's behavior -- edit these SKILL.md files to customize how the agent works
- `data/` is the agent's database -- all state is stored here as flat files
- No build step, no compilation, no server to start

### Configuration

#### settings.json

The file `.claude/settings.json` controls the agent's permissions and hooks:

```json
{
  "permissions": {
    "allow": ["Bash(git *)", "Read", "Edit", "Write", "Glob", "Grep"],
    "deny": ["Read(./.entire/metadata/**)"]
  },
  "hooks": { ... }
}
```

**Permissions** -- what tools the agent is allowed to use:
- `Bash(git *)` -- can run git commands only (no arbitrary shell commands)
- `Read`, `Edit`, `Write` -- can read and modify data files
- `Glob`, `Grep` -- can search files and content

**Hooks** -- lifecycle events (session start/end, tool use). These reference the optional `entire` CLI tool for telemetry. If `entire` is not installed, the hooks are silently skipped and the agent works normally.

#### Customizing agent behavior

To change how the agent operates, edit the SKILL.md files in `.claude/skills/`:

| File | What to edit |
|---|---|
| `orchestrator/SKILL.md` | Routing logic, workflow templates, conversation style |
| `group-formation/SKILL.md` | Registration fields, matching algorithm, scheduling rules |
| `material-collection/SKILL.md` | Resource types, metadata fields, recommendation logic |
| `learning-plan/SKILL.md` | Plan structure, design principles, week templates |
| `quiz-design/SKILL.md` | Quiz format (questions, points, frequency), grading rules |
| `progress-tracking/SKILL.md` | Status thresholds, report sections, streak rules |

Changes take effect immediately in the next conversation -- no restart needed.

### Updating & Version Control

#### Saving your data with git

The agent modifies files in `data/` as members register, join groups, and take quizzes. To save a snapshot:

```bash
git add data/
git commit -m "Update: new members joined, quiz results recorded"
```

#### Pulling updates

If the repository is updated with new skills or features:

```bash
git pull origin main
```

Your `data/` files are preserved as long as there are no conflicts.

#### Resetting to a clean state

To start fresh with only the pre-populated sample data:

```bash
git checkout -- data/
```

> **Warning:** This discards all member registrations, quiz results, and progress. Commit your data first if you want to keep it.

---

## Quick Start

Here's the fastest path from zero to a working study group:

```
You:   "Hi, I'm Alex. I'm interested in quantum mechanics at the beginner level. 
        I can study about 5 hours per week, mostly on weekends."

Agent: [Registers you as a persona, shows matching groups, asks to confirm]

You:   "Yes, I'll join the Quantum & Particle Physics beginner group."

Agent: [Promotes you to member, adds you to the group]

You:   "What materials does the group have?"

Agent: [Shows the 2 beginner-level books: Feynman Lectures Vol. III and Zettili]

You:   "Create a 6-week learning plan for our group."

Agent: [Builds a week-by-week plan with objectives, materials, and milestones]

You:   "Generate a quiz for week 1."

Agent: [Creates a quiz aligned to week 1 objectives with answer key]
```

---

## Architecture Overview

### How the Agent Works

The agent is built on Claude Code's **skill system** -- a set of Markdown files that define specialized capabilities. When you type a message, the **orchestrator** skill analyzes your intent and delegates to the right specialist:

```
Your message
    |
    v
Orchestrator (routes by intent)
    |
    +---> group-formation     (register, join, leave, list)
    +---> material-collection (add, search, rate, recommend)
    +---> learning-plan       (create, modify, view plans)
    +---> quiz-design         (generate, grade, answer keys)
    +---> progress-tracking   (log, report, alerts, streaks)
```

### Skill Dependency Order

Some skills depend on others. The orchestrator respects this order:

```
group-formation  (must exist before anything group-specific)
       |
       v
material-collection  (gather resources first)
       |
       v
learning-plan  (plan uses materials)
       |
       v
quiz-design  (quizzes align to plan objectives)

progress-tracking  (can run anytime after a group exists)
```

### Configuration

The agent's behavior is configured in `.claude/settings.json`:

- **Permissions**: The agent can read, write, and edit files; run git commands; and search the codebase. Access to `.entire/metadata/` is denied.
- **Hooks**: Session lifecycle events (start, end, stop) and tool-use events (pre/post task, todo updates) are managed by the harness.

You do not need to modify `settings.json` for normal use.

---

## User Manual

### 1. Registering as a New Member

Registration creates your profile so the agent knows your interests, level, and availability.

#### What the agent asks for

| Field | Required | Description | Example |
|---|---|---|---|
| **Name** | Yes | Your full name | "Maria Chen" |
| **Interests** | Yes (can add later) | Topics you want to study | quantum mechanics, particle physics |
| **Current classes** | No | Classes you're enrolled in | PHYS301, MATH202 |
| **Level per interest** | No (defaults to beginner) | beginner / intermediate / advanced | quantum mechanics: intermediate |
| **Hours per week** | No | How much time you can commit | 6 |
| **Preferred times** | No | When you're available | evenings, weekends |

#### What happens behind the scenes

1. The agent generates a member ID from your name (e.g., `maria-chen`).
2. Your profile is saved as a **persona** in `data/personas/maria-chen.json`.
3. You are a candidate until you join a group -- at that point, your file moves to `data/members/`.

#### Partial registration

You don't need all the details upfront. This is perfectly fine:

> "I'm Sam Park. I'm not sure what I want to study yet."

The agent saves your name and asks follow-up questions when you're ready.

#### Profile format

Your JSON profile looks like this:

```json
{
  "id": "maria-chen",
  "name": "Maria Chen",
  "interests": ["quantum-mechanics", "particle-physics", "linear-algebra"],
  "classes": ["PHYS301", "MATH202"],
  "levels": {
    "quantum-mechanics": "intermediate",
    "particle-physics": "beginner",
    "linear-algebra": "advanced"
  },
  "availability": {
    "hours_per_week": 6,
    "preferred_times": ["evenings", "weekends"]
  },
  "groups": [],
  "registered": "2026-04-05"
}
```

---

### 2. Browsing & Joining Groups

#### Level-specific groups

Every group targets a **single level** (beginner, intermediate, or advanced). The same topic may have separate groups at different levels. This ensures materials, plans, and quizzes are appropriate for everyone in the group.

#### Viewing available groups

Ask the agent to list groups. It will show a table including the **meeting schedule**:

| # | Group | Level | Meeting Schedule | Materials | Members |
|---|---|---|---|---|---|
| 1 | Quantum & Particle Physics (Beginner) | Beginner | Sat 10:00 AM (online) | 2 books | 2 |
| 2 | Quantum & Particle Physics (Intermediate) | Intermediate | Wed 7:00 PM (online) | 4 books | 2 |
| 3 | Astrophysics & General Relativity (Beginner) | Beginner | Sun 6:00 PM (online) | 2 books | 1 |
| ... | ... | ... | ... | ... | ... |

#### Auto-matching

The agent scores groups based on your interests:
- **+2 points** for a match on the group's primary topic
- **+1 point** for a match on the group's related interests
- Groups with score >= 1 are shown as matches
- Your self-assessed level determines which level-group you're placed in

#### Meeting schedules

Every group has a **regular meeting time** computed from all members' availability. When the agent shows you matched groups, it includes the meeting day, time, and mode (online/in-person):

- If your availability fits the group's schedule, you're good to go.
- If there's a conflict, the agent flags it and offers to **re-negotiate** the meeting time with the group after you join.
- When you join or leave, the schedule is automatically re-evaluated to accommodate the updated membership.

You can also ask to change the schedule at any time:

> "Can we move the quantum beginner meeting to Sunday afternoon?"

#### Joining

When you confirm a match, the agent:
1. Adds the group ID to your `groups` array
2. Moves your file from `data/personas/` to `data/members/`
3. Adds your ID to the group's `members` array
4. Re-checks the meeting schedule to accommodate your availability

You can join **multiple groups** across different topics.

#### Proposing a new topic

If your interest doesn't match any existing group, tell the agent. It will create a new group if the topic is **fundamentally different** from what already exists (not a subtopic of an existing group).

- "Electrodynamics" -- new group (not covered by any existing group)
- "Nuclear physics" -- would fit under the existing Quantum & Particle Physics group

#### Switching levels

If you realize your level assessment was off:

> "I want to switch from the quantum beginner group to intermediate."

The agent removes you from one and adds you to the other.

#### Leaving a group

> "I want to leave the thermodynamics group."

If you leave all groups, your profile moves back from `data/members/` to `data/personas/`.

---

### 3. Collecting Learning Materials

Materials are learning resources shared within a group -- textbooks, articles, videos, lecture notes, exercises, and more.

#### Adding a resource

The agent collects:

| Field | Required | Description |
|---|---|---|
| **Title** | Yes | Name of the resource |
| **Type** | Yes | book / article / video / notes / exercise / other |
| **URL** | No | Link to the resource |
| **Tags** | Yes | Topic tags for searchability |
| **Difficulty** | Yes | beginner / intermediate / advanced |
| **Description** | No | What the resource covers |

Each resource gets:
- A JSON entry in `data/materials/{group-id}/index.json`
- A Markdown file at `data/materials/{group-id}/{material-id}.md` with full details, prerequisites, and a group notes section

#### Resource Markdown format

```markdown
# Introduction to Quantum Mechanics (3rd Ed.) -- Griffiths

- **Type:** book
- **URL:** https://example.com
- **Contributor:** maria-chen
- **Tags:** quantum-mechanics, undergraduate, foundational
- **Difficulty:** intermediate
- **Added:** 2026-04-05

## Description
[What the resource covers and why it's useful]

## Prerequisites
[What you should know before using this resource]

## Group Notes
_(Members can append notes here)_
```

#### What you can do with materials

| Action | What it does |
|---|---|
| **Search** | Find materials by tag, difficulty, type, or contributor |
| **Rate** | Give a score (1-5); the agent computes the group average |
| **Annotate** | Add notes visible to the whole group |
| **Archive** | Hide a resource from default searches (not deleted) |
| **Recommend** | The agent suggests what to read next based on your plan and progress |

#### How recommendations work

1. The agent reads your group's learning plan
2. Identifies the current or next week's topics
3. Finds materials tagged with those topics that you haven't completed yet
4. Ranks by: topic relevance > difficulty match > rating
5. Shows the top 3-5 with reasons

---

### 4. Creating a Learning Plan

A learning plan is a structured week-by-week study schedule for a group.

#### What the agent needs

| Input | Required | Description |
|---|---|---|
| **Group** | Yes | Which group the plan is for |
| **Duration** | Yes | Number of weeks |
| **Hours per week** | Yes | Time commitment |
| **Starting knowledge** | No | What the group already knows |
| **Goal** | No | What the group wants to achieve |
| **Class to extend** | No | A current class to go deeper than |

#### What the plan contains

Each week includes:
- **Topic** for the week
- **Learning objectives** (measurable)
- **Material references** linked from the group's catalog
- **Activities** (at least one collaborative task per week)
- **Milestone** (a measurable checkpoint)

#### Design principles

The agent follows these principles when building plans:

1. **Build on classroom content** -- extend, don't repeat what a class already covers
2. **Spiral progression** -- revisit earlier concepts in deeper contexts
3. **Mix theory and practice** -- alternate reading with problem-solving
4. **Group activities** -- at least one collaborative task per week
5. **Clear milestones** -- measurable per-week checkpoints

#### Extending a class

If your group is taking a class together, tell the agent the syllabus or topic list. It will:
- Identify what the class covers superficially or skips
- Build a plan that fills those gaps
- Note which class topics each week extends

#### Modifying a plan

You can ask the agent to:
- Add or remove weeks
- Reorder topics
- Adjust the pace
- Update material references (the agent validates that referenced materials exist)

#### Storage

Plans are saved to `data/plans/{group-id}/plan.json`.

---

### 5. Generating Quizzes & Assessments

The agent creates assessments aligned to your learning plan objectives.

#### Creating an assessment

Tell the agent:

| Input | Required | Description |
|---|---|---|
| **Group** | Yes | Which group |
| **Scope** | Yes | Which weeks or topics to cover |
| **Type** | No | quiz / test / practice set (default: quiz) |
| **Question types** | No | Multiple-choice, short-answer, true/false, problem-solving, essay |
| **Difficulty mix** | No | Default: 40% easy, 40% medium, 20% hard |
| **Time limit** | No | Minutes allowed |

#### Question design

The agent designs questions following Bloom's taxonomy:
- **Remember / Understand** -- recall and explain concepts
- **Apply** -- use concepts in new situations
- **Analyze / Evaluate** -- compare, critique, or design solutions

Every question includes an explanation (for objective questions) or a rubric (for open-ended ones). No trick questions -- the goal is to test understanding.

#### Output modes

| Mode | What you get |
|---|---|
| **Student view** | Questions only (for distribution to the group) |
| **Answer key** | Questions + correct answers + explanations |
| **Grading rubric** | Point allocations + rubric criteria for open-ended questions |

#### Submitting and grading answers

1. Tell the agent your answers (e.g., "1. B, 2. A, 3. True")
2. The agent scores objective questions automatically
3. For open-ended questions, it evaluates against the rubric
4. Results are saved to your progress record
5. You get feedback: strong areas, weak areas with material recommendations, and next steps

#### Storage

Assessments are saved to `data/assessments/{group-id}/{assessment-id}.json`.

Assessment IDs follow the format: `{topic-slug}-{type}-week{N}-{4-char-hex}` (e.g., `wave-functions-quiz-week2-a3f1`).

---

### 6. Tracking Progress

The progress tracker monitors individual and group performance over time.

#### Logging completed work

Tell the agent what you finished:

> "I finished reading Schutz chapters 1-3 and completed the week 2 quiz."

The agent records:
- **Materials completed** (with date, notes, and optional score)
- **Assessment scores** (date, score, total, percentage)
- **Milestones met** (checked against the learning plan)
- **Activity streaks** (consecutive weeks with at least one completion)

#### Member status categories

| Status | Criteria |
|---|---|
| **Ahead** | Current week > group average + 1 |
| **On-track** | Within 1 week of average AND avg score >= 70% |
| **Needs-help** | More than 1 week behind average OR avg score < 60% |
| **Inactive** | No progress logged in 2+ weeks |

#### Progress reports

Reports contain five sections:

1. **Group overview** -- plan progress, average assessment score, milestone completion rate
2. **Individual breakdown** -- table with each member's current week, avg score, materials done, status, streak
3. **Alerts** -- flags members with needs-help or inactive status with suggested remediation
4. **Celebrations** -- recognizes milestone achievements and study streaks
5. **Recommendations** -- who should review what, suggested peer pairings, whether to generate the next quiz

#### Streaks

- A streak increments when you complete at least 1 material or assessment in a calendar week
- Resets to 0 after a week with no activity
- Displayed in reports to encourage consistent participation

#### Storage

- Per-member: `data/progress/{group-id}/{member-id}.json`
- Group summary: `data/progress/{group-id}/summary.json`

---

### 7. Managing Groups & Members

#### Quick reference

| Action | What to do |
|---|---|
| **List all groups** | "Show me all active groups" |
| **List all members** | "Who is in the quantum beginner group?" |
| **List all personas** | "Show me registered personas who haven't joined a group" |
| **Add member to group** | "Add alex-rivera to the astrophysics beginner group" |
| **Remove member** | "Remove maria-chen from the quantum group" |
| **Deactivate a group** | "Deactivate the thermodynamics advanced group" (sets status to inactive, runs quit flow for all members) |

#### Group JSON format

```json
{
  "id": "quantum-particle-physics-beginner",
  "name": "Quantum & Particle Physics (Beginner)",
  "interest": "quantum-mechanics",
  "related_interests": ["particle-physics", "nuclear-physics", "optics"],
  "level": "beginner",
  "members": ["priya-sharma", "lily-tanaka"],
  "schedule": {
    "day": "Saturday",
    "time": "10:00",
    "duration_minutes": 60,
    "mode": "online",
    "note": "Common slot based on members' weekend availability"
  },
  "created": "2026-04-02",
  "status": "active"
}
```

Key fields:
- `interest` -- the group's primary topic (used for matching)
- `related_interests` -- secondary topics (also used for matching, at lower weight)
- `level` -- beginner, intermediate, or advanced (determines material difficulty)
- `schedule` -- the group's regular meeting time, computed from members' availability (`null` if no members yet)
- `status` -- "active" or "inactive"

---

## Common Workflows

The orchestrator handles multi-step workflows automatically. You can trigger them in a single prompt.

### New Group Onboarding (end-to-end)

> "Let's set up the quantum beginner group end-to-end."

What happens (in order):
1. **group-formation** -- verify/create the group, confirm members
2. **material-collection** -- gather initial resources, confirm catalog
3. **learning-plan** -- create the week-by-week study plan
4. **quiz-design** -- generate the Week 1 quiz
5. **progress-tracking** -- initialize progress files for all members

### Weekly Check-in

> "Run a weekly check-in for the astrophysics intermediate group."

What happens:
1. **progress-tracking** -- log what members completed this week
2. **progress-tracking** -- generate the group progress report
3. **quiz-design** -- generate a quiz for the completed week (if not done yet)
4. **material-collection** -- recommend materials for next week

### Struggling Member Support

> "Priya is falling behind in quantum. Help her catch up."

What happens:
1. **progress-tracking** -- identify the specific gaps and weak topics
2. **material-collection** -- find easier or supplementary materials
3. **quiz-design** -- generate targeted practice problems at lower difficulty
4. **learning-plan** -- optionally adjust the pace for the member

---

## Prompting Guide

The agent responds to natural language. No special syntax, commands, or formatting required. Below are examples organized by task.

### Registering & Joining

| What You Want | Example Prompt |
|---|---|
| Register with full details | "Hi, I'm Alex Rivera. I'm interested in astrophysics (intermediate) and thermodynamics (beginner). I'm taking PHYS201 and ASTR210. I can do about 7 hours per week, evenings and weekends." |
| Register with minimal info | "I'd like to sign up. My name is Sam Park." |
| Add interests later | "I think I'm interested in quantum mechanics, probably at the beginner level." |
| Browse available groups | "What groups are available?" |
| Join a specific group | "I'd like to join the Astrophysics & Relativity beginner group." |
| Get auto-matched | "Can you match me to groups based on my interests?" |
| Change level | "Actually, I think I'm more intermediate in quantum mechanics. Can I switch to the intermediate group?" |
| Propose a new topic | "I don't see anything on electrodynamics. Can we start a group for that?" |
| Leave a group | "I want to leave the thermodynamics group." |
| Check meeting schedule | "When does the quantum beginner group meet?" |
| Change meeting time | "Can we move the quantum beginner meeting to Sunday afternoon?" |
| Switch to in-person | "Let's make the astrophysics group meetings in-person." |

### Collecting & Finding Materials

| What You Want | Example Prompt |
|---|---|
| Add a resource | "Add Griffiths' Introduction to Quantum Mechanics to the quantum intermediate group." |
| Add with details | "Add this video to our group: 'MIT 8.04 Lecture 1' at https://example.com, tagged quantum-mechanics, beginner difficulty." |
| Search materials | "What materials do we have tagged with statistical-mechanics?" |
| Get recommendations | "What should I read next based on our learning plan?" |
| Rate a resource | "I'd give the Feynman lectures a 5 out of 5." |
| Annotate | "Add a note to the Griffiths book: chapters 1-3 are most relevant for our first two weeks." |

### Learning Plans

| What You Want | Example Prompt |
|---|---|
| Create a plan | "Create an 8-week learning plan for the quantum beginner group, about 5 hours per week." |
| Extend a class | "We're all taking PHYS201. Create a plan that goes deeper than what the class covers." |
| Set a goal | "Our goal is to understand the basics of the Standard Model by the end of the plan." |
| Modify a plan | "Move the topic on wave functions from week 4 to week 3." |
| View the plan | "Show me our current learning plan." |

### Quizzes & Assessments

| What You Want | Example Prompt |
|---|---|
| Generate a quiz | "Create a quiz on weeks 1-2 of our quantum plan." |
| Specify format | "Make a 10-question multiple-choice quiz on thermodynamic potentials." |
| Practice problems | "Give me some practice problems on general relativity, medium difficulty." |
| Get the answer key | "Show me the answer key for the week 2 quiz." |
| Submit answers | "Here are my answers for the quiz: 1. B, 2. A, 3. C, 4. True, 5. False." |
| Request feedback | "How did I do? What should I review?" |

### Tracking Progress

| What You Want | Example Prompt |
|---|---|
| Log completion | "I finished reading Schutz chapters 1-3 and watched the MIT lecture." |
| Check your progress | "How am I doing in the astrophysics group?" |
| Group report | "Show me the progress report for the thermodynamics beginner group." |
| Find who needs help | "Are any members falling behind?" |
| Celebrate streaks | "Who has the longest study streak?" |

### Multi-Step Workflows

| What You Want | Example Prompt |
|---|---|
| Onboard a new group | "Let's set up the quantum beginner group end-to-end: collect materials, create a learning plan, and generate the first quiz." |
| Weekly check-in | "Run a weekly check-in for the astrophysics intermediate group." |
| Help someone struggling | "Priya is falling behind in quantum. Can you find her extra materials and create some practice problems?" |

### Prompting Tips

1. **Be specific about which group** -- include the topic and level when you have multiple groups.
   - Good: "Create a quiz for the quantum **beginner** group."
   - Vague: "Create a quiz for quantum."

2. **Give all your info at once** when registering -- it saves back-and-forth.
   - Efficient: "I'm Lee Park, interested in thermodynamics (intermediate) and quantum mechanics (beginner). I can do 6 hrs/week, mostly weekends."
   - Also fine: "I'm Lee Park." (the agent will ask follow-up questions)

3. **You can combine requests** -- the orchestrator handles multi-step flows.
   - "Add this book to our materials, then update the learning plan to include it in week 4."

4. **Use natural phrasing** -- all of these work the same way:
   - "What groups can I join?"
   - "Show me the available study groups."
   - "List groups."

5. **Say what you don't know** -- the agent will keep partial info and fill in later.
   - "I'm not sure what level I am, but I'm curious about particle physics."

---

## Data Model Reference

All persistent data is stored as JSON and Markdown files under `data/`. No database required.

### Directory structure

```
data/
  personas/{member-id}.json          # Registered candidates (not yet in a group)
  members/{member-id}.json           # Active members (assigned to 1+ groups)
  groups/{group-id}.json             # Group definitions and rosters
  materials/{group-id}/
    index.json                       # Resource catalog for the group
    {material-id}.md                 # Individual resource with description & notes
  plans/{group-id}/plan.json         # Weekly learning plan
  assessments/{group-id}/
    {assessment-id}.json             # Quizzes, tests, practice sets
  progress/{group-id}/
    {member-id}.json                 # Per-member progress log
    summary.json                     # Aggregate group stats
```

### Member lifecycle

```
Register --> data/personas/    (candidate -- no group yet)
                |
          Join group(s)
                |
                v
            data/members/      (active participant -- tracked by progress)
                |
          Leave all groups
                |
                v
            data/personas/     (back to candidate status)
```

### ID conventions

| Entity | Format | Example |
|---|---|---|
| Member/Persona | lowercase hyphenated name | `maria-chen` |
| Group | `{topic-slug}-{level}` | `quantum-particle-physics-beginner` |
| Material | lowercase slug of title | `griffiths-quantum-mechanics` |
| Assessment | `{topic}-{type}-week{N}-{hex}` | `wave-functions-quiz-week2-a3f1` |

### Key relationships

```
Persona/Member --[groups]--> Group --[members]--> Member
Group --[materials dir]--> Material catalog
Group --[plans dir]--> Learning Plan --[materials refs]--> Materials
Group --[assessments dir]--> Assessment --[covers_weeks]--> Plan weeks
Group --[progress dir]--> Member Progress --[assessments]--> Assessment scores
```

---

## Skills Reference

All agent skills live in `.claude/skills/`. Each skill is a self-contained Markdown file that defines the agent's behavior for a specific domain.

| Skill | File | Purpose |
|---|---|---|
| **orchestrator** | `.claude/skills/orchestrator/SKILL.md` | Master coordinator -- parses intent, routes to skills, manages multi-skill workflows |
| **group-formation** | `.claude/skills/group-formation/SKILL.md` | Member registration, interest & level matching, group creation, quit flow |
| **material-collection** | `.claude/skills/material-collection/SKILL.md` | Resource CRUD, search, ratings, annotations, recommendations |
| **learning-plan** | `.claude/skills/learning-plan/SKILL.md` | Week-by-week study plans with objectives, materials, activities, milestones |
| **quiz-design** | `.claude/skills/quiz-design/SKILL.md` | Assessment generation, answer keys, rubrics, grading, feedback |
| **progress-tracking** | `.claude/skills/progress-tracking/SKILL.md` | Progress logging, status tracking, reports, alerts, streaks, celebrations |

### Orchestrator routing

The orchestrator matches your message to a skill using trigger phrases:

| Trigger Phrases | Routed To |
|---|---|
| "new group", "add member", "find partners", "register", "join" | group-formation |
| "add resource", "find materials", "recommend reading", "share link" | material-collection |
| "create plan", "schedule", "syllabus", "extend class", "weekly plan" | learning-plan |
| "quiz", "test", "practice problems", "assessment", "exam" | quiz-design |
| "progress", "how am I doing", "report", "milestone", "check-in" | progress-tracking |

If your request is ambiguous, the orchestrator will ask a clarifying question.

---

## Current Pre-Populated Data

The project ships with sample data for a physics learning community, ready for immediate use.

### Personas (9 registered candidates)

| Name | Interests | Level(s) | Availability |
|---|---|---|---|
| Maria Chen | Quantum mechanics, particle physics, linear algebra | Intermediate / Beginner / Advanced | 6 hrs/week, evenings & weekends |
| Priya Sharma | Quantum mechanics, mathematics, physics | -- | -- |
| Sofia Petrov | Particle physics, QFT, experimental physics | -- | -- |
| Lily Tanaka | Particle physics, quantum mechanics, experimental physics | -- | -- |
| Emma Larsson | Classical mechanics, relativity, mathematics | Intermediate / Beginner | -- |
| Omar Hassan | Classical mechanics, general relativity, mathematical physics | Advanced / Intermediate | 5 hrs/week, afternoons & evenings |
| Alex Rivera | Astrophysics, thermodynamics, general relativity | Intermediate / Intermediate / Beginner | 7 hrs/week, evenings & weekends |
| James Okafor | Thermodynamics, quantum mechanics, physics education | -- | -- |
| David Kim | Thermodynamics, statistical mechanics, computational physics | Beginner / Intermediate | 5 hrs/week |

### Groups (8 level-specific groups)

| # | Group | Level | Meeting Schedule | Materials | Members |
|---|---|---|---|---|---|
| 1 | Quantum & Particle Physics (Beginner) | Beginner | Sat 10:00 AM, online | 2 books | 2 |
| 2 | Quantum & Particle Physics (Intermediate) | Intermediate | Wed 7:00 PM, online | 4 books | 2 |
| 3 | Quantum & Particle Physics (Advanced) | Advanced | TBD (no members yet) | 1 book | 0 |
| 4 | Astrophysics & General Relativity (Beginner) | Beginner | Sun 6:00 PM, online | 2 books | 1 |
| 5 | Astrophysics & General Relativity (Intermediate) | Intermediate | Thu 4:00 PM, online | 4 books | 1 |
| 6 | Astrophysics & General Relativity (Advanced) | Advanced | TBD (no members yet) | 1 book | 0 |
| 7 | Thermodynamics & Statistical Mechanics (Beginner) | Beginner | Sat 2:00 PM, online | 4 books | 2 |
| 8 | Thermodynamics & Statistical Mechanics (Advanced) | Advanced | TBD (no members yet) | 2 books | 0 |

### Materials (20 curated textbooks)

**Quantum & Particle Physics:**
- Beginner: Feynman Lectures Vol. III, Zettili
- Intermediate: Griffiths QM, Cohen-Tannoudji, Shankar, Griffiths Particles
- Advanced: Halzen & Martin

**Astrophysics & General Relativity:**
- Beginner: Schutz, Hartle
- Intermediate: Carroll, Zee, Carroll & Ostlie, Maoz
- Advanced: Misner, Thorne & Wheeler

**Thermodynamics & Statistical Mechanics:**
- Beginner: Schroeder, Kittel & Kroemer, Blundell, Stowe
- Advanced: Pathria & Beale, Landau & Lifshitz

### Not yet created

| Data | Status |
|---|---|
| Learning plans | Ready to create (ask the agent) |
| Assessments | Ready to generate (ask the agent) |
| Progress records | Initialized when progress tracking starts |

---

## Troubleshooting

| Problem | Solution |
|---|---|
| **"No groups found"** | Check that `data/groups/` contains `.json` files. The agent can create groups for you. |
| **Agent doesn't route correctly** | Be more specific in your prompt. Include keywords like "register", "quiz", or "progress report". |
| **"Member not found"** | Check whether the person is still in `data/personas/` (not yet promoted) or `data/members/`. |
| **Materials not showing** | Materials are scoped to a specific group. Make sure you're asking about the right group ID. |
| **Plan references missing materials** | The agent validates material IDs. If a material was archived or deleted, update the plan. |
| **Data directory missing** | The agent creates directories as needed. You can also run `mkdir -p data/{personas,members,groups,materials,plans,assessments,progress}`. |
| **Hooks errors on startup** | The `settings.json` hooks reference `entire` CLI commands. These are optional and won't block the agent if unavailable. |

---

## Tips

- **You can join multiple groups** -- if your interests span topics, the agent matches you to all relevant groups at the right level.
- **No interest yet? No problem** -- register with just your name and availability. The agent keeps your profile for later.
- **Materials drive everything** -- the more resources your group collects, the better the learning plans and quizzes will be.
- **Check in weekly** -- the progress tracker rewards consistency with streaks and flags anyone falling behind early.
- **Level up** -- as you progress, switch from a beginner group to intermediate or advanced.
- **Conversation is stateful** -- the agent remembers context within a session, so you don't need to repeat the group name every time.
- **The agent suggests next steps** -- after every action, it recommends what to do next. Follow the flow or ask for something else.
