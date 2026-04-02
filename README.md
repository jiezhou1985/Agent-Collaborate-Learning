# Agent-Collaborate-Learning

An AI agent that connects people around common interests for collaborative learning outside of classes. It helps groups collect teaching materials, plan structured learning, design assessments, and track everyone's progress.

## What It Does

- **Group Formation** -- Register members, match by shared interests, form study groups
- **Material Collection** -- Gather, tag, search, and curate learning resources contributed by group members
- **Learning Plans** -- Create week-by-week study plans that extend and supplement classroom content
- **Quiz & Test Design** -- Generate assessments aligned to learning objectives, with grading and feedback
- **Progress Tracking** -- Monitor individual and group progress, flag struggles, celebrate milestones

## Skills

All agent skills live in `.claude/skills/`:

| Skill | File | Purpose |
|---|---|---|
| orchestrator | `.claude/skills/orchestrator/SKILL.md` | Master coordinator -- routes requests, manages workflows |
| group-formation | `.claude/skills/group-formation/SKILL.md` | Member registration and interest-based matching |
| material-collection | `.claude/skills/material-collection/SKILL.md` | Resource gathering, curation, and recommendations |
| learning-plan | `.claude/skills/learning-plan/SKILL.md` | Structured study plans extending class content |
| quiz-design | `.claude/skills/quiz-design/SKILL.md` | Assessment generation, answer keys, and grading |
| progress-tracking | `.claude/skills/progress-tracking/SKILL.md` | Progress logging, reports, alerts, and celebrations |

## Data Model

All persistent data is stored as JSON and Markdown files under `data/`:

```
data/
  members/{member-id}.json          # Individual profiles
  groups/{group-id}.json             # Group definitions
  materials/{group-id}/
    index.json                       # Resource catalog
    {material-id}.md                 # Individual resources
  plans/{group-id}/plan.json         # Weekly learning plans
  assessments/{group-id}/
    {assessment-id}.json             # Quizzes and tests
  progress/{group-id}/
    {member-id}.json                 # Per-member progress
    summary.json                     # Aggregate group stats
```

## Getting Started

1. Start a conversation with the agent
2. Register members with their interests and current classes
3. Form a group around a shared interest
4. Collect learning materials from the group
5. Create a learning plan that extends your class content
6. Generate quizzes to check understanding
7. Track progress and adjust as needed
