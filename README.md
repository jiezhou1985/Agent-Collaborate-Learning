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

## Prompting Guide

The agent responds to natural language -- no special syntax required. Below are example prompts organized by what you want to do. Use them as-is or adapt them to your situation.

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

You can request entire workflows in one prompt:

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

## Tips

- **You can join multiple groups** -- if your interests span topics, the agent will match you to all relevant groups at the right level.
- **No interest yet? No problem** -- register with just your name and availability; the agent keeps your profile for later.
- **Materials drive everything** -- the more resources your group collects, the better the learning plans and quizzes will be.
- **Check in weekly** -- the progress tracker rewards consistency with streaks and flags anyone falling behind early.
- **Level up** -- as you progress, you can switch from a beginner group to intermediate or advanced.
