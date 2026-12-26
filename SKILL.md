---
name: Unfinished Project Closure Decision Planner
description: "Decides the fate of every unfinished project at year end: finish, park with a restart trigger, or close and salvage the parts. Trigger with /unfinished-project-closure-decision-planner, or in plain words such as use Unfinished Project Closure Decision Planner for this. Help trigger: /unfinished-project-closure-decision-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Unfinished Project Closure Decision Planner

Author: Aryanmouli Cherupalli

Theme: Year-End Wrap-Up and 2027 Planning

Decides the fate of every unfinished project at year end: finish, park with a restart trigger, or close and salvage the parts.

## How to trigger this skill

**Command style**

- `/unfinished-project-closure-decision-planner`
- `/unfinished-project-closure-decision-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Unfinished Project Closure Decision Planner for this"
- "Decides the fate of every unfinished project at year end: finish, park with a restart trigger, or close and salvage the parts."
- "Run /unfinished-project-closure-decision-planner on my details"

**Help style** - hear what this skill does without running it:

- `/unfinished-project-closure-decision-planner help`
- "What does /unfinished-project-closure-decision-planner do?"
- "What does this skill do?"
- "Explain the Unfinished Project Closure Decision Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. list of unfinished projects
2. time and money already spent on each
3. what each would still need to finish

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score each project on remaining effort versus likely payoff.
2. Separate sunk cost from future value.
3. Assign finish, park, or close with a written reason.
4. For parked items set a restart trigger and review date.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
UNFINISHED PROJECT CLOSURE DECISION PLANNER RESULT
Decisions: <...>
Reasons: <...>
Restart triggers: <...>
Salvage list: <...>
```

## Honesty rules

- Never keep a project alive only because of sunk cost; say so plainly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Projects: blog redesign 80 percent done, course outline stalled, tool prototype unused.

Output:

```
UNFINISHED PROJECT CLOSURE DECISION PLANNER RESULT
Decisions: Finish blog redesign; park course; close tool prototype.
Reasons: Blog needs two hours; course needs demand proof; tool has no users.
Restart triggers: Course restarts if 20 waitlist signups arrive by March.
Salvage list: Reuse tool prototype auth code in the blog project.
```
