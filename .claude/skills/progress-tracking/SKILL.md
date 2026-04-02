---
name: progress-tracking
description: Use when a user wants to log completed materials or activities, record quiz scores, check individual or group progress, generate progress reports, or identify members who need help or deserve recognition.
---

# Progress Tracking

## When to Use

- Log a member's completed material or activity
- Record quiz/test scores
- Check individual or group progress
- Identify who is falling behind or excelling
- Generate a progress report
- Celebrate milestones

## Data Locations

- Per-member progress: `data/progress/{group-id}/{member-id}.json`
- Group summary: `data/progress/{group-id}/summary.json`
- Learning plan: `data/plans/{group-id}/plan.json`
- Assessments: `data/assessments/{group-id}/`

Ensure `data/progress/{group-id}/` exists before writing.

## Member Progress JSON Structure

```json
{
  "member_id": "jane-doe",
  "group_id": "ml-beginners-spring26",
  "last_updated": "2026-04-02",
  "current_week": 3,
  "materials_completed": [
    {
      "material_id": "eigenvalue-lecture",
      "completed": "2026-03-20",
      "notes": "Great explanation of decomposition"
    },
    {
      "material_id": "matrix-ops-exercises",
      "completed": "2026-03-22",
      "score": "85%"
    }
  ],
  "assessments": [
    {
      "assessment_id": "ml-quiz-week1-x1y2",
      "date": "2026-03-25",
      "score": 28,
      "total": 30,
      "percentage": 93.3
    },
    {
      "assessment_id": "ml-quiz-week2-z3w4",
      "date": "2026-04-01",
      "score": 22,
      "total": 30,
      "percentage": 73.3
    }
  ],
  "milestones_met": [
    {
      "week": 1,
      "milestone": "Complete exercise set with 80%+ accuracy",
      "met": true,
      "date": "2026-03-22"
    },
    {
      "week": 2,
      "milestone": "Implement simple regression",
      "met": true,
      "date": "2026-04-01"
    }
  ],
  "streak_weeks": 3,
  "flags": []
}
```

## Logging Progress

1. Ask for: **group-id**, **member-id**, **what was completed** (material, activity, or assessment).
2. Read the member's progress JSON (create it if it doesn't exist with empty arrays).
3. Append the completion entry to the appropriate array.
4. Check if any milestones from the learning plan are now met:
   - Read `data/plans/{group-id}/plan.json`
   - Compare completed materials and scores against week milestones
   - If milestone is met, add to `milestones_met` and announce it
5. Update `current_week` based on the latest milestone met.
6. Update `last_updated` timestamp.
7. Update the group summary.

## Group Summary JSON Structure

```json
{
  "group_id": "ml-beginners-spring26",
  "last_updated": "2026-04-02",
  "plan_weeks_total": 8,
  "average_current_week": 2.5,
  "members": {
    "jane-doe": {
      "current_week": 3,
      "avg_score": 83.3,
      "materials_completed": 5,
      "status": "on-track"
    },
    "john-smith": {
      "current_week": 2,
      "avg_score": 68.0,
      "materials_completed": 3,
      "status": "needs-help"
    }
  },
  "milestones_completion_rate": {
    "week_1": 1.0,
    "week_2": 0.5
  }
}
```

## Status Categories

| Status | Criteria |
|---|---|
| **ahead** | Current week > group average + 1 |
| **on-track** | Within 1 week of group average AND avg assessment score >= 70% |
| **needs-help** | More than 1 week behind group average OR avg score < 60% |
| **inactive** | No progress logged in 2+ weeks (compare `last_updated` to today) |

Compute status every time progress is logged or a report is generated.

## Progress Report Generation

When asked for a report, produce these sections:

### 1. Group Overview
- Plan progress: weeks completed vs. total
- Average assessment score across all members
- Overall milestone completion rate

### 2. Individual Breakdown

```
| Member | Current Week | Avg Score | Materials Done | Status | Streak |
|--------|-------------|-----------|----------------|--------|--------|
| Jane Doe | 3 | 83.3% | 5 | on-track | 3 wks |
| John Smith | 2 | 68.0% | 3 | needs-help | 1 wk |
```

### 3. Alerts

Flag members with `needs-help` or `inactive` status:

```
ALERT: John Smith (john-smith)
  Status: needs-help
  Reason: Average score 68% (below 70% threshold), 1 week behind group average
  Suggestion: Review Week 2 materials, schedule study session with Jane who scored well on those topics
```

### 4. Celebrations

Recognize achievements:

```
MILESTONE: Jane Doe completed Week 3 milestone!
  "Implement gradient descent from scratch" -- achieved 2026-04-02
  Current streak: 3 weeks on track
```

### 5. Recommendations

Actionable next steps for the group:
- Which members should review what
- Whether the group is ready to move on or needs to consolidate
- Suggested pairings (strong + struggling members on specific topics)
- Whether to generate a quiz for the latest completed week

## Initializing Progress

When a new group is created or onboarding completes:
1. Create empty progress JSON for each member in the group
2. Create initial summary JSON with all members at week 0
3. Set all statuses to "on-track"

## Streak Tracking

- A streak increments when a member completes at least one material or assessment in a given week
- A streak resets to 0 after a week with no logged activity
- Streaks are shown in reports to encourage consistent participation
