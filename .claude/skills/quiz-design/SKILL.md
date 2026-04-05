---
name: quiz-design
description: Use when a user wants to generate quizzes, tests, or practice problems for a learning group, grade submitted attempts, or create answer keys and rubrics.
---

# Quiz / Test Design

## When to Use

- Generate a quiz for a specific week or topic
- Create a comprehensive test covering multiple weeks
- Design practice problems at a specific difficulty
- Review or edit an existing assessment
- Generate answer keys or grading rubrics
- Grade a member's submitted answers

## Data Locations

- Assessments: `data/assessments/{group-id}/{assessment-id}.json`
- Learning plan: `data/plans/{group-id}/plan.json`
- Materials catalog: `data/materials/{group-id}/index.json`

Ensure `data/assessments/{group-id}/` exists before writing.

## Standard Biweekly Quiz Format

Groups that meet weekly should have a quiz **every 2 weeks**. The standard format is:

- **10 single-choice questions** (A, B, C, D) -- 10 points each = **100 points**
- **1 harder calculation/problem-solving question** with work shown -- **10 points**
- **Total: 110 points**
- **Time limit: 30 minutes**
- Each member completes the quiz individually and submits answers online
- The agent returns the score immediately upon submission

### Difficulty distribution for the 10 single-choice questions
- Questions 1-4: **easy** (recall, definitions)
- Questions 5-9: **medium** (application, comparison)
- Question 10: **hard** (analysis, multi-step reasoning)
- Question 11 (calculation): **hard** (requires showing work)

### Auto-generation for new groups
When a new group is created, automatically generate the first biweekly quiz (covering weeks 1-2 topics) using materials from the group's catalog. Subsequent quizzes are generated on request or as part of the weekly check-in workflow.

## Assessment Generation Flow

1. Read the group's learning plan (if exists) or materials catalog to identify target topics.
2. Ask for (or use defaults):
   - **Scope**: which week(s) or topic(s) to cover? (default: next 2 weeks)
   - **Type**: quiz (standard biweekly), test (15-30 questions), or practice set (open-ended problems)
   - **Question types**: default biweekly quiz uses 10 single-choice + 1 calculation; other formats can mix MC, short-answer, true/false, problem-solving, essay
   - **Difficulty distribution**: default as above (4 easy, 5 medium, 1 hard SC + 1 hard calculation)
   - **Time limit**: default 30 minutes for biweekly quiz
3. Generate questions aligned to the plan's objectives or material topics.
4. Save the assessment JSON.

## Assessment JSON Structure

```json
{
  "id": "ml-quiz-week3-a1b2",
  "group_id": "ml-beginners-spring26",
  "title": "Week 3 Quiz: Gradient Descent",
  "type": "quiz",
  "covers_weeks": [3],
  "topics": ["gradient-descent", "learning-rate", "cost-functions"],
  "created": "2026-04-02",
  "time_limit_minutes": 20,
  "total_points": 30,
  "questions": [
    {
      "number": 1,
      "type": "multiple-choice",
      "difficulty": "easy",
      "points": 3,
      "question": "What does the learning rate control in gradient descent?",
      "options": [
        "A) The number of features",
        "B) The step size of parameter updates",
        "C) The number of iterations",
        "D) The size of the dataset"
      ],
      "correct": "B",
      "explanation": "The learning rate determines how large each step is when updating parameters toward the minimum of the cost function."
    },
    {
      "number": 2,
      "type": "short-answer",
      "difficulty": "medium",
      "points": 5,
      "question": "Explain why a very high learning rate can prevent convergence.",
      "rubric": "Should mention overshooting the minimum, oscillation, or divergence. Full marks for a concrete example or diagram description.",
      "max_points": 5
    },
    {
      "number": 3,
      "type": "problem-solving",
      "difficulty": "hard",
      "points": 8,
      "question": "Given cost function J(w) = (w-3)^2, starting at w=0 with learning rate 0.1, compute the first 3 iterations of gradient descent. Show your work.",
      "rubric": "Correct gradient: 2(w-3). Each iteration: w_new = w - 0.1 * 2(w-3). Iteration 1: w=0.6, Iteration 2: w=1.08, Iteration 3: w=1.464. Award partial credit for correct formula with arithmetic errors.",
      "max_points": 8
    }
  ]
}
```

## Question Design Guidelines

1. **Align to objectives** -- every question must map to a stated objective from the learning plan week(s).
2. **Bloom's taxonomy spread** -- include questions at multiple cognitive levels:
   - **Remember/Understand**: definitions, true/false, basic multiple-choice
   - **Apply**: solve a problem using the concept
   - **Analyze/Evaluate**: compare approaches, explain trade-offs, debug errors
3. **No trick questions** -- the goal is learning, not trapping. Questions should test understanding.
4. **Include explanations** -- every question gets an `explanation` field (for MC/TF) or `rubric` field (for open-ended) revealed after grading.
5. **Rubrics for open-ended** -- short-answer, essay, and problem-solving questions must have clear scoring criteria.
6. **Difficulty balance** -- default to 40% easy / 40% medium / 20% hard unless user specifies otherwise.

## Assessment ID Generation

Format: `{topic-slug}-{type}-week{N}-{4-char-hex}`, e.g., `gradient-descent-quiz-week3-a1b2`.

## Output Modes

| Mode | What to Show | When to Use |
|---|---|---|
| **Student view** | Questions only, no answers or explanations | Default. For distribution to members. |
| **Answer key** | Questions + correct answers + explanations | After grading or when requested. |
| **Grading rubric** | Point allocations + rubric criteria for open-ended | For whoever is grading. |

Present **student view** by default. Offer to generate the answer key as a separate output.

## Grading an Attempt

When a member submits answers:

1. Ask for: **group-id**, **assessment-id**, **member-id**, and their answers (numbered).
2. For objective questions (MC, TF): compare against `correct` field, mark right/wrong.
3. For open-ended questions (short-answer, essay, problem-solving): evaluate against the `rubric` and provide specific feedback on what was correct, partially correct, or missing.
4. Compute score: points earned / total points, as both fraction and percentage.
5. Record results in progress data at `data/progress/{group-id}/{member-id}.json` (via progress-tracking skill).
6. Generate feedback:
   - **Strong areas**: topics where the member scored well
   - **Weak areas**: topics needing review, with specific material recommendations
   - **Overall**: encouraging summary with actionable next steps

## Grading Output Format

### Standard biweekly quiz (110 points)

```
## Results: {Member Name} -- {Assessment Title}

Score: 90/110 (81.8%)

Single-choice: 80/100 (8 of 10 correct)
Calculation:   10/10

| # | Type | Difficulty | Points | Result |
|---|------|------------|--------|--------|
| 1 | MC   | easy       | 10/10  | Correct |
| 2 | MC   | easy       | 10/10  | Correct |
| 3 | MC   | easy       | 10/10  | Correct |
| 4 | MC   | easy       | 0/10   | Wrong (correct: B) |
| 5 | MC   | medium     | 10/10  | Correct |
| 6 | MC   | medium     | 10/10  | Correct |
| 7 | MC   | medium     | 10/10  | Correct |
| 8 | MC   | medium     | 0/10   | Wrong (correct: A) |
| 9 | MC   | medium     | 10/10  | Correct |
| 10| MC   | hard       | 10/10  | Correct |
| 11| Calc | hard       | 10/10  | Full marks |

### Feedback
- Strong: Good understanding of fundamentals (Q1-3, Q5-7)
- Review needed: Topics covered in Q4 and Q8 -- revisit [specific material]
- Overall: Solid performance. Focus on [weak topic] before the next quiz.
```

### Other assessment formats

```
## Results: {Member Name} -- {Assessment Title}

Score: 24/30 (80.0%)

| # | Type | Difficulty | Points | Result |
|---|------|------------|--------|--------|
| 1 | MC | easy | 3/3 | Correct |
| 2 | short-answer | medium | 4/5 | Partial |
| 3 | problem | hard | 5/8 | Partial |

### Feedback
- Strong: Good understanding of learning rate basics (Q1)
- Review needed: Gradient computation -- review the chain rule application (Q3)
- Suggested materials: [Chain Rule Refresher], [Gradient Descent Worked Examples]
```

## Editing an Assessment

- **Add question**: append to questions array, update total_points
- **Remove question**: remove and renumber, update total_points
- **Edit question**: modify in place, validate points still sum correctly
- **Change difficulty**: adjust the distribution, regenerate or replace questions as needed
