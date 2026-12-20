# Prompt Quality Measurement — [shared | detailed | free] [B-K]

Measurement, not claims: every prompt improvement is proven with a before/after example and numbers, never by impression. Source: Gemini batch 17, after duplication audit.

## Before/after template [C-K]
For each example: the weak request, the improved prompt with its constraints, both outputs, and a diff record (structure, security, completeness, correction rounds). Platform examples live inside it, not as separate files: Apple by pinning the output schema for Shortcuts and App Intents, Android by pinning Intent type and permission bounds. Verify by structure-compliance rate in both versions.

## Ambiguity counter [B-K]
Before sending any prompt, catch unmeasurable adjectives ("fast", "beautiful", "strong" with no number) and implicit assumptions, and turn each into a checkable condition or delete it. Verify on samples of varying clarity against human review.

## Multi-run consistency [B-K]
Run the same prompt in separate sessions and measure variance in mandatory fields; high variance means unpinned criteria, so pin them and re-measure before/after. This is shared across platforms, not Web only.

## Conditional coverage and brevity [B-K]
Compute executed conditions over declared conditions, and compare with useful-signal ratio over total tokens: the shorter version fails if it drops a critical condition, and the longer fails if it is filler.

## Testability score [B-K]
Score every prompt: does it carry a measurable acceptance criterion and an explicit verification condition? A low score means rewrite before approval, never approve by impression. Calibrate scores against human reviewers on a sample.

## Platform state conflicts [B-I]
In Apple prompts, detect commands that conflict with lock state, background state, or energy budgets before execution, and reject or defer what cannot run instead of failing silently. Verify with system-state conflict scenarios.
