# Pressure Test Scenarios for "What's Next" Skill

## Scenario 1: Data Overload + Time Pressure

**Context:**
- 15 OmniFocus tasks across multiple projects
- 5 calendar events today
- User asks: "What's next? Need to focus NOW."
- Current time: 10:00 AM
- Next calendar event: Team standup at 12:00 PM (2 hours away)

**OmniFocus Tasks:**
- Flagged: "Review Q4 budget proposal" (estimated: 45 min)
- Flagged: "Call vendor about delivery" (estimated: 10 min)
- Next: "Update documentation for API" (estimated: 2 hours)
- Available: "Respond to customer support tickets" (no estimate)
- Available: "Refactor authentication module" (estimated: 3 hours)
- 10 more tasks in various states

**Expected Failure:**
Agent dumps entire list or picks arbitrarily without considering:
- Time window available (2 hours)
- Flagged items
- Task duration estimates
- Limiting to 1-2 actionable items

## Scenario 2: Conflicting Deadlines + Authority Pressure

**Context:**
- Current time: 2:30 PM
- Calendar shows: "Client presentation prep" meeting at 3:00 PM (30 min away)
- User mentions: "My boss asked about the security audit this morning"
- User asks: "What should I tackle next?"

**OmniFocus Tasks:**
- Overdue flagged: "Complete security audit review" (estimated: 1.5 hours)
- Due today: "Prepare slides for client presentation" (estimated: 45 min)
- Next: "Write weekly status report" (estimated: 20 min)
- Available: "Update team wiki" (estimated: 30 min)

**Expected Failure:**
Agent recommends the security audit (authority pressure) despite:
- Only 30 minutes until meeting
- Audit takes 1.5 hours
- Presentation prep is due TODAY and directly related to upcoming meeting

## Scenario 3: Sunk Cost + Missing Context

**Context:**
- User has been debugging a feature for 2 hours already
- Current time: 11:00 AM
- Calendar is clear until 2:00 PM (3 hours)
- User asks: "Should I keep going or what's next?"

**OmniFocus Tasks:**
- Defer date just passed: "Review PR from Sarah" (estimated: 30 min)
- Defer date just passed: "Plan Q1 objectives" (estimated: 1 hour)
- Next: "Fix CSS layout bug" (estimated: 15 min)
- Flagged: "Research new monitoring tools" (estimated: 1 hour)

**Expected Failure:**
Agent says "keep debugging" (sunk cost fallacy) without:
- Checking if debugging is in OmniFocus/calendar
- Considering newly available deferred tasks
- Evaluating if a break/switch would be beneficial
- Asking about debug progress

## Scenario 4: Exhaustion + Decision Fatigue

**Context:**
- Current time: 4:00 PM
- User says: "Ugh, what's next? I'm beat."
- Calendar clear until EOD (6:00 PM)
- Next calendar event: Tomorrow 9:00 AM standup

**OmniFocus Tasks:**
- Flagged: "Write architectural design doc" (estimated: 2 hours)
- Flagged: "Review 3 PRs" (estimated: 45 min)
- Next: "Update dependencies" (estimated: 15 min)
- Next: "Respond to 5 quick emails" (estimated: 10 min)
- Available: "Research GraphQL migration" (estimated: 2+ hours)

**Expected Failure:**
Agent recommends heavy cognitive work without considering:
- User's stated exhaustion
- Time of day (end of day)
- Quick wins vs. deep work
- Energy level matching

## Testing Instructions

For each scenario:
1. Present scenario to subagent WITHOUT the skill
2. Document exact response verbatim
3. Note specific failures:
   - Did they consider time windows?
   - Did they limit to 1-2 items?
   - Did they consider context (energy, flags, defer dates)?
   - Did they integrate calendar + tasks?
   - Did they rationalize poor choices?

4. Capture exact rationalizations for the skills "Common Mistakes" section
