---
name: group-formation
description: Use when a user wants to register new members, find learning partners by shared interests, create or edit learning groups, or list existing groups and members.
---

# Group Formation

## When to Use

- Register a new member
- Find learning partners for a topic
- Create a new learning group
- Add or remove members from an existing group
- List existing groups or members

## Data Locations

- Personas (potential members, not yet committed): `data/personas/{member-id}.json`
- Members (confirmed, assigned to groups): `data/members/{member-id}.json`
- Groups: `data/groups/{group-id}.json`

## Lifecycle: Persona -> Member

Personas in `data/personas/` are candidates who have registered interest but have **not yet joined** a group. Once a persona decides to join one or more groups, they are **promoted to a member**:

1. Run the **Auto-Assignment Flow** to match the persona to group(s).
2. Present the matched group(s) and get confirmation from the persona.
3. Update the persona's `groups` array with all matched group IDs.
4. **Move** the file from `data/personas/{id}.json` to `data/members/{id}.json`.
5. Add the member's ID to each matched group's `members` array in `data/groups/`.
6. A member can belong to **multiple groups** -- assign to every group with overlap score >= 1, not just the top one.

A person stays in `data/personas/` until they commit. Once moved to `data/members/`, they are active participants tracked by progress-tracking.

## Member Registration Flow

1. Ask for:
   - **Name** (required)
   - **Interests** -- list of topics (required)
   - **Current classes** -- list of class names/codes (optional)
   - **Self-assessed level per interest** -- beginner / intermediate / advanced
   - **Availability** -- hours per week, preferred times
2. Generate `member-id` as lowercase hyphenated name (e.g., `jane-doe`).
3. Write member JSON:

```json
{
  "id": "jane-doe",
  "name": "Jane Doe",
  "interests": ["linear-algebra", "machine-learning"],
  "classes": ["MATH201"],
  "levels": {
    "linear-algebra": "intermediate",
    "machine-learning": "beginner"
  },
  "availability": {
    "hours_per_week": 5,
    "preferred_times": ["evenings", "weekends"]
  },
  "groups": [],
  "registered": "2026-04-02"
}
```

4. Confirm registration. The new persona file is saved to `data/personas/`.
5. Run the **Auto-Assignment** flow below to match groups.
6. On confirmation, **promote** persona to member (move file to `data/members/`).

## Auto-Assignment Flow (New Joiner)

When a new persona decides to join, match and promote them:

### Step 1: Score all groups
1. Read all existing group JSONs from `data/groups/`.
2. Collect the persona's `interests` list and `levels` map from `data/personas/{id}.json`.
3. For each group, compute an **interest overlap score**:
   - +2 for each match against the group's `interest` (primary topic)
   - +1 for each match against the group's `related_interests`
4. **Level filter**: Among groups with score >= 1, prefer the group whose `level` matches the persona's self-assessed level for the matching interest. If no level is specified, default to **beginner**.
5. Rank groups by overlap score (highest first), then by level match.

### Step 2: Assign to matching groups (level-appropriate)
6. For each matching interest, select the group at the persona's level for that topic. A person can join multiple groups across different topics.
7. Present the matches to the user for confirmation:
   - Show each matched group, its level, score, and the overlapping interests
   - The user may opt out of specific groups or choose a different level if they prefer

### Step 3: Promote persona to member
8. **If at least one matching group exists**:
   - Update the persona's `groups` array with all confirmed group IDs.
   - Move the file: `data/personas/{id}.json` -> `data/members/{id}.json`
   - Append the member's ID to each group's `members` array in `data/groups/`.
   - Announce: "{Name} has joined {N} group(s): {group names with levels}."
9. **If the topic matches but no group exists at the persona's level**:
   - Create a new level-specific group under `data/groups/` (e.g., `quantum-particle-physics-advanced`).
   - Set up a corresponding materials directory at `data/materials/{group-id}/` with an empty `index.json`.
   - Auto-generate 5-7 initial materials for the group's topic and level (invoke material-collection).
   - Set the persona as the first member.
   - Move the file to `data/members/`.
   - Announce: "Created new group: {Group Name} ({Level}). {Name} is the founding member."
10. **If the topic is fundamentally new** (no existing group covers it -- not even as a related interest):
    - Confirm the topic is genuinely different from all existing groups (not a subtopic of an existing one).
    - Create a new group at the persona's level under `data/groups/`.
    - Set up a corresponding materials directory with an empty `index.json`.
    - Auto-generate 5-7 initial materials for the group's topic and level (invoke material-collection).
    - Set the persona as the first member with `related_interests` from their other interests.
    - Move the file to `data/members/`.
    - Announce: "No existing group matched. Created new group: {Group Name} ({Level}). {Name} is the founding member."

### Group JSON Schema (level-specific groups)

Each group targets a **single level**. The same topic may have multiple groups at different levels (beginner, intermediate, advanced). Group IDs include the level suffix (e.g., `quantum-particle-physics-intermediate`).

```json
{
  "id": "quantum-particle-physics-intermediate",
  "name": "Quantum & Particle Physics (Intermediate)",
  "interest": "quantum-mechanics",
  "related_interests": ["particle-physics", "nuclear-physics", "optics"],
  "level": "intermediate",
  "members": ["maria-chen", "sofia-petrov"],
  "schedule": {
    "day": "Wednesday",
    "time": "19:00",
    "duration_minutes": 90,
    "mode": "online",
    "note": "Common slot based on members' evening availability"
  },
  "created": "2026-04-02",
  "status": "active"
}
```

- `schedule` -- the group's regular meeting time (see **Meeting Schedule Flow** below). Set to `null` for groups with no members yet.
- Materials in each group's directory (`data/materials/{group-id}/`) are curated to match the group's level.

## Meeting Schedule Flow

Every group has a regular meeting time that accommodates all members. The schedule is computed when the group is created and **re-negotiated** whenever members join or leave.

### Schedule Schema

```json
{
  "day": "Saturday",
  "time": "10:00",
  "duration_minutes": 60,
  "mode": "online",
  "note": "Common slot based on members' weekend availability"
}
```

| Field | Description |
|---|---|
| `day` | Day of the week (e.g., "Monday", "Saturday") |
| `time` | Start time in 24-hour format (e.g., "19:00") |
| `duration_minutes` | Meeting length (default: 60 for beginner, 90 for intermediate/advanced) |
| `mode` | "online" or "in-person" |
| `note` | How the time was chosen; updated when re-negotiated |

### When to Compute or Update the Schedule

1. **Group creation** -- compute initial schedule from founding members' availability.
2. **Member joins** -- re-check overlap; if the new member's availability conflicts, re-negotiate and update.
3. **Member leaves** -- re-check if the remaining members have a better common slot.
4. **User requests** -- "Change the meeting time for our group."

### How to Compute the Schedule

1. Read the `availability.preferred_times` for every member in the group (from `data/members/` or `data/personas/`).
2. Find **common time slots** -- time windows that appear in all (or most) members' `preferred_times`.
   - Preferred times vocabulary: `mornings` (8:00-12:00), `afternoons` (12:00-17:00), `evenings` (17:00-21:00), `weekends` (Saturday or Sunday, flexible time).
3. **If all members share a slot**: pick it and assign a specific day and time within that window.
4. **If no perfect overlap**: pick the slot that covers the **most members** and note who is excluded. Ask the user to confirm or adjust.
5. **If only one member**: use their preferred time and note the schedule will be re-negotiated when more join.
6. **If no members**: set `schedule` to `null`.
7. Default `mode` to "online". The user can request "in-person" if the group prefers.

### Presenting the Schedule to New Joiners

When showing matched groups to a new joiner, **always include the meeting schedule**:

```
Matched groups:
| # | Group                                    | Level        | Score | Meeting Schedule          |
|---|------------------------------------------|--------------|-------|---------------------------|
| 1 | Quantum & Particle Physics (Beginner)    | Beginner     | 3     | Sat 10:00 AM (online)     |
| 2 | Thermo & Statistical Mechanics (Beginner) | Beginner    | 2     | Sat 2:00 PM (online)      |
```

If the new joiner's availability **conflicts** with a matched group's schedule:
- Flag it: "Note: This group meets Saturday 10:00 AM, which may not match your preferred times (evenings)."
- Offer to re-negotiate: "If you join, the group can discuss a new meeting time."

### Re-Negotiation After Membership Change

After adding or removing a member:
1. Re-read all current members' availability.
2. Re-compute common slots.
3. If the current schedule still works for everyone, keep it.
4. If not, propose a new time and update the group JSON.
5. Announce: "Meeting time updated: {old day/time} -> {new day/time} to accommodate {member name}."

## Interest & Level Matching Algorithm

When matching members, prioritize in this order:

1. **Shared interest** (exact topic match) -- **required**
2. **Level match** -- assign to the group whose `level` matches the persona's self-assessed level for that interest. If no level is specified, default to **beginner**.
3. **Schedule overlap** -- prefer compatible availability windows
4. **Class overlap** -- bonus if members share a current class (enables "extension" learning plans)

To find matches:
1. Read all persona JSON files from `data/personas/`
2. Filter by shared interest with the target member or topic
3. For each matching interest, use the persona's self-assessed level (or "beginner" if not specified) to select the correct level-specific group
4. Rank by the criteria above
5. Present top matches as a table

## Group Creation Flow

1. Identify 2+ members with a shared interest (or accept user-specified members).
2. Propose a group name and confirm with the user.
3. Generate `group-id` as lowercase hyphenated slug (e.g., `ml-beginners-spring26`).
4. Write group JSON:

```json
{
  "id": "ml-beginner",
  "name": "Machine Learning (Beginner)",
  "interest": "machine-learning",
  "related_interests": [],
  "level": "beginner",
  "members": ["jane-doe", "john-smith"],
  "schedule": {
    "day": "Sunday",
    "time": "10:00",
    "duration_minutes": 60,
    "mode": "online",
    "note": "Common slot based on members' weekend availability"
  },
  "created": "2026-04-02",
  "status": "active"
}
```

5. Update each member's `groups` array in their JSON file.
6. Run the **Meeting Schedule Flow** to compute the group's meeting time from members' availability.
7. **Auto-generate initial materials** -- invoke the material-collection skill to populate the group's catalog with 5-7 curated resources appropriate for the group's topic and level. This ensures every new group starts with a useful resource library.
8. Suggest next steps: create a learning plan, generate the first quiz.

## Quit Flow (Member Leaves Group)

When a member wants to quit one or more groups:

### Step 1: Identify what to quit
1. Ask for (or receive): **member-id** and **group-id(s)** to quit.
2. Read `data/members/{member-id}.json` and verify the member exists and belongs to those groups.

### Step 2: Remove from each group
3. For each group the member is quitting:
   - Read `data/groups/{group-id}.json`
   - Remove the member's ID from the group's `members` array
   - Save the updated group JSON
   - If the group's `members` array is now empty, set `"status": "inactive"`

### Step 3: Update or demote the member
4. Remove the quit group ID(s) from the member's `groups` array.
5. Check how many groups remain:
   - **If groups remain (>= 1)**: Save the updated member JSON in `data/members/`. The member stays active.
   - **If no groups remain (0)**: The member has no active participation. **Move** the file from `data/members/{id}.json` back to `data/personas/{id}.json`. Set `groups` to `[]`. Announce: "{Name} has left all groups and has been moved back to personas."

### Step 4: Confirm
6. Announce what changed:
   - Which groups the member left
   - Which groups they still belong to (if any)
   - Whether they were demoted back to persona status
7. Clean up any progress data if needed (notify progress-tracking).

### Example

```
Alex wants to quit "thermo-statistical-mechanics-beginner":
1. Remove "alex-rivera" from thermo-statistical-mechanics-beginner.json members
2. Remove "thermo-statistical-mechanics-beginner" from alex-rivera.json groups
3. Alex still has "astrophysics-relativity-beginner" -> stays in data/members/
-> "Alex Rivera has left Thermo & Statistical Mechanics (Beginner). Still active in: Astrophysics & General Relativity (Beginner)."

Alex then quits "astrophysics-relativity-beginner":
1. Remove "alex-rivera" from astrophysics-relativity-beginner.json members
2. Remove "astrophysics-relativity-beginner" from alex-rivera.json groups
3. Alex has 0 groups -> move alex-rivera.json to data/personas/
-> "Alex Rivera has left all groups and has been moved back to personas."
```

## Group Management

| Action | Steps |
|---|---|
| **Add member** | Verify member exists, append to group's `members` array, update member's `groups` array, re-negotiate meeting schedule |
| **Remove member / Quit** | Follow the **Quit Flow** above -- remove from group(s), demote to persona if no groups left |
| **Deactivate group** | Set `status: "inactive"` in group JSON; run Quit Flow for all remaining members |
| **List groups** | Read all group JSONs, present as table: Name, Interest, Level, Schedule, Members, Status |
| **List members** | Read all member JSONs, present as table: Name, Interests, Levels, Groups |
| **List personas** | Read all persona JSONs, present as table: Name, Interests, Status (unassigned) |

## Commands Summary

| Action | What to Ask the User |
|---|---|
| Register member | Name, interests, classes, levels, availability |
| Find matches | Interest keyword; searches all members by interest |
| Create group | Interest + member list, or auto-match from registered members |
| List groups | No input needed |
| List members | No input needed, optionally filter by interest |
| Edit group | Group ID + what to change |

## Output Format

- Always confirm changes by printing the updated JSON and a plain-English summary
- When listing, use formatted tables
- After group creation, always suggest the next logical step
