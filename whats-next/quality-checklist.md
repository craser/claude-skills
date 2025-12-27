# Quality Checklist for whats-next Skill

## GREEN Phase - Write Minimal Skill
- [x] Name uses only letters, numbers, hyphens: "whats-next" ✓
- [x] YAML frontmatter with only name and description (max 1024 chars): ~145 chars ✓
- [x] Description starts with "Use when...": Yes ✓
- [x] Description written in third person: Yes ✓
- [x] Description focuses on WHEN (triggers), not WHAT (workflow): Yes ✓
- [x] Keywords throughout for search: "what's next", "focus", "prioritizing", "OmniFocus", "Calendar" ✓
- [x] Clear overview with core principle: Yes ✓
- [x] Address specific baseline failures: Yes (ambiguity, options, over-prescription) ✓
- [x] Code inline OR link to separate file: Inline code (AppleScript + OmniFocus query) ✓
- [x] One excellent example: Executable examples provided ✓
- [x] Run scenarios WITH skill - verify agents comply: Done and documented ✓

## REFACTOR Phase - Close Loopholes
- [x] Identify NEW rationalizations from testing: Yes (documented in loophole-testing.md) ✓
- [x] Add explicit counters: Yes (empty data guidance, "NEVER either...or...") ✓
- [x] Build rationalization table: Yes (Common Mistakes section) ✓
- [x] Create red flags list: Yes ("Red Flags - STOP" section) ✓
- [x] Re-test until bulletproof: Yes (re-tested empty data scenario) ✓

## Quality Checks
- [x] Small flowchart only if decision non-obvious: No flowchart (process is linear) ✓
- [x] Quick reference table: Yes (numbered list) ✓
- [x] Common mistakes section: Yes (table with 6 mistakes) ✓
- [x] No narrative storytelling: Yes (focused on technique) ✓
- [x] Supporting files only for tools or heavy reference: Test files appropriate ✓

## Token Efficiency
- Word count: 723 words
- Target for "other skills": < 500 words (still be concise)
- Assessment: Over target but justified by:
  * Multiple edge cases (exhaustion, empty data, debugging, etc.)
  * Comprehensive common mistakes table
  * Red flags list
  * Executable code examples
  * Special cases section needed for bulletproofing
- Verdict: Acceptable given complexity

## Deployment
- [ ] Commit skill to git (if configured)
- [ ] Consider contributing back via PR

## Status: READY FOR DEPLOYMENT

All quality checks passed. The skill is tested, bulletproof, and ready for use.
