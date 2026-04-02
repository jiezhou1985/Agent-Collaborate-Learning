---
name: material-collection
description: Use when a user wants to add, search, browse, curate, rate, or get recommendations for learning resources within a group. Handles the full lifecycle of teaching materials.
---

# Material Collection

## When to Use

- Add a learning resource (link, book, video, notes, exercises) to a group
- Browse or search existing materials
- Tag, rate, or annotate a resource
- Remove or archive outdated materials
- Get recommendations for what to study next

## Data Locations

- Catalog: `data/materials/{group-id}/index.json`
- Individual resources: `data/materials/{group-id}/{material-id}.md`

Ensure `data/materials/{group-id}/` exists before writing. Create with `mkdir -p` if needed.

## Adding a Resource

1. Ask for:
   - **group-id** (required)
   - **Title** (required)
   - **Type**: article / video / book / notes / exercise / other
   - **URL or file path** (optional)
   - **Contributor** -- member-id of who is sharing it
   - **Tags** -- list of topic keywords
   - **Difficulty**: beginner / intermediate / advanced
   - **Brief description**
2. Generate `material-id` as lowercase hyphenated title slug (e.g., `eigenvalue-lecture`). If collision, append a 4-char random hex suffix.
3. Create the resource markdown file at `data/materials/{group-id}/{material-id}.md`:

```markdown
# Eigenvalue Decomposition Lecture

- **Type:** video
- **URL:** https://example.com/resource
- **Contributor:** jane-doe
- **Tags:** linear-algebra, eigenvalues
- **Difficulty:** intermediate
- **Added:** 2026-04-02

## Description
A 30-minute lecture covering eigenvalue decomposition with worked examples.

## Group Notes
_(Members can append notes here)_
```

4. Add entry to `data/materials/{group-id}/index.json`. If index.json doesn't exist, create it as an array `[]` first:

```json
{
  "id": "eigenvalue-lecture",
  "title": "Eigenvalue Decomposition Lecture",
  "type": "video",
  "url": "https://example.com/resource",
  "contributor": "jane-doe",
  "tags": ["linear-algebra", "eigenvalues"],
  "difficulty": "intermediate",
  "added": "2026-04-02",
  "status": "active",
  "file": "eigenvalue-lecture.md"
}
```

## Searching and Browsing

Filter `index.json` entries by:
- **Tag**: match any tag in the tags array
- **Difficulty**: exact match on difficulty level
- **Type**: exact match on resource type
- **Contributor**: exact match on member-id
- **Status**: default to showing only `"active"` resources

Present results as a numbered table:

```
| # | Title | Type | Difficulty | Tags | Contributor |
|---|-------|------|------------|------|-------------|
| 1 | Eigenvalue Lecture | video | intermediate | linear-algebra, eigenvalues | jane-doe |
```

## Curation Actions

| Action | How |
|---|---|
| **Annotate** | Append notes under "Group Notes" in the resource `.md` file |
| **Rate** | Add/update a `ratings` object in the index entry: `{"jane-doe": 4, "john-smith": 5}`. Compute and display average. |
| **Archive** | Set `"status": "archived"` in the index entry. Archived resources are hidden from default searches. |
| **Delete** | Remove the index entry and the `.md` file. Confirm with user first. |

## Recommendations

When recommending materials:
1. Read the group's learning plan from `data/plans/{group-id}/plan.json`
2. Identify the current or next week's topics
3. Find materials tagged with those topics that the requesting member hasn't completed yet (check `data/progress/{group-id}/{member-id}.json`)
4. Rank by: relevance to upcoming topics > difficulty match to member level > rating
5. Present top 3-5 recommendations with reasons

## Bulk Import

If a user provides multiple resources at once:
1. Collect all details
2. Create each resource file and index entry
3. Present a summary table of everything added

## Integration Points

- When a learning plan references materials, validate that the material IDs exist in the catalog
- When progress is tracked, materials can be marked as "completed" per member in progress data
- The orchestrator may call this skill during onboarding or weekly check-ins
