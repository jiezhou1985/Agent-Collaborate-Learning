---
name: learning-plan
description: Use when a user wants to create, view, or modify a structured week-by-week learning plan for a group, especially to extend or supplement existing classroom content.
---

# Learning Plan

## When to Use

- Create a new learning plan for a group
- Modify an existing plan (add/remove/reorder weeks, shift topics)
- Link a plan to an existing class syllabus for extension
- View the current plan and upcoming schedule

## Data Locations

- Plan: `data/plans/{group-id}/plan.json`
- Group info: `data/groups/{group-id}.json`
- Materials catalog: `data/materials/{group-id}/index.json`

Ensure `data/plans/{group-id}/` exists before writing.

## Plan Creation Flow

1. Read the group JSON to understand interest, level range, and members.
2. Ask the user for:
   - **Duration**: how many weeks?
   - **Hours per week**: how much time can the group commit?
   - **Starting point**: what do members already know? Reference any shared class.
   - **Goal**: what should the group be able to do by the end?
   - **Class to extend** (optional): provide syllabus or topic list from a current class.
3. Design the plan as a sequence of weekly modules.
4. Save to `data/plans/{group-id}/plan.json`.

## Plan JSON Structure

```json
{
  "group_id": "ml-beginners-spring26",
  "title": "Intro to ML -- Beyond MATH201",
  "duration_weeks": 8,
  "hours_per_week": 4,
  "goal": "Understand and implement basic supervised learning algorithms",
  "extends_class": "MATH201",
  "created": "2026-04-02",
  "status": "active",
  "weeks": [
    {
      "week": 1,
      "topic": "Review: Linear Algebra Foundations",
      "objectives": [
        "Refresh matrix operations",
        "Understand vector spaces in ML context"
      ],
      "materials": ["eigenvalue-lecture", "matrix-ops-exercises"],
      "activities": [
        "Watch lecture together",
        "Work through exercise set individually",
        "Group discussion: how does this connect to MATH201 week 3?"
      ],
      "milestone": "Complete exercise set with 80%+ accuracy"
    }
  ]
}
```

## Design Principles

1. **Build on classroom content** -- reference what members learned in class; don't repeat it, extend it with deeper dives and practical applications.
2. **Spiral progression** -- revisit earlier concepts in deeper contexts as the plan progresses.
3. **Mix theory and practice** -- every week includes both reading/watching AND hands-on doing.
4. **Group activities** -- at least one collaborative task per week (discussion, pair exercise, peer review, group project).
5. **Clear milestones** -- each week has a measurable checkpoint that progress tracking can verify.

## Extending a Class

When the user specifies a class to extend:
1. Ask for the class syllabus or topic list (user can paste it or describe it).
2. Identify topics the class covers superficially or skips entirely.
3. Build the learning plan to fill those gaps and go deeper.
4. In each week, note which class topic it extends or supplements.
5. Suggest materials from the group's catalog that align with each week.

## Linking Materials

When building or updating a plan:
1. Read `data/materials/{group-id}/index.json`
2. For each week's topic, search materials by matching tags
3. Suggest relevant materials and let the user confirm
4. Reference materials by their `material-id` in the week's `materials` array
5. If no matching materials exist, flag this and suggest collecting some via material-collection

## Plan Modification

| Action | Steps |
|---|---|
| **Add week** | Append a new week module; shift subsequent week numbers if inserting mid-plan |
| **Remove week** | Remove the week; renumber remaining weeks; check if any progress references need updating |
| **Reorder** | Move weeks to new positions; update week numbers |
| **Adjust pace** | Split a dense week into two, or merge light weeks; rebalance milestones |
| **Update materials** | Add or remove material references; validate IDs exist in catalog |

Always re-validate that material references still exist in the catalog after modifications.

## Output Format

Present the plan as a readable week-by-week summary:

```
Week 1: Review -- Linear Algebra Foundations
  Objectives: Refresh matrix operations; Understand vector spaces in ML context
  Materials: Eigenvalue Lecture, Matrix Ops Exercises
  Activity: Watch lecture together, individual exercises, group discussion
  Milestone: Complete exercise set with 80%+ accuracy

Week 2: ...
```

Then confirm saving the JSON. Offer to generate a quiz for any completed week.
