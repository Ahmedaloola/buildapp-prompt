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

## Fair before/after measurement protocol [shared | detailed | free] [B-K]
Source: Gemini batch 24, after duplication audit. No invented numbers: every figure comes from a documented actual run, and whatever was not measured is written as "not measured", never estimated.

- **Fair sample and manual baseline card [B-K]:** Before running, fix the baseline card: the same task, the same inputs, the model and its settings, and the correction-round limit agreed in advance. "Before" and "after" run on the same sample, changing one variable at a time so any difference is attributable. Verify by matching both cards before comparing.
- **Reproduction record [B-K]:** For every run record its date, the prompt version or fingerprint, the model, the inputs, and the full output, so someone else can rerun it and reach the same result or document the difference. Without a record there is no measurement, only an impression.
- **Truncation detector [B-K]:** Inspect the output for silent cut-off: an unfinished list, a section announced but never delivered, or an ending cut with no signal. Truncation is a completeness error recorded with its location, never counted as silent partial success. Verify by comparing announced sections with delivered ones.
- **Correction-round log and stopping rule [B-K]:** Log every correction round: the error, the correction requested, and whether it was fixed or a new error appeared. Stop at the limit fixed on the baseline card, or immediately if a round repeats the same error; report the actual round count, not a wished one.
- **Error severity classifier [B-K]:** Classify every measured error: fatal (security, leakage, or a broken explicit constraint), basic (a declared condition not executed), improvement (wording or ordering). One fatal error fails the whole measurement however much the other figures improved.

## Actual measurement record — smoke check 2026-12-21 [B-K]
First documented measurement, not an estimate: a single-file RTL HTML tasks page with localStorage persistence and textContent rendering, no libraries. Result: passed, local retest of the described logic 10 of 10 (add, empty rejection, toggle, delete, save and reload, XSS sanitization), zero correction rounds, zero fatal errors. Not measured in that check: completion time; the actual CART.md was not used, and the model code itself was not tested in a real browser. A second, final measurement from the actual CART on 2026-12-21: selections marked as-is, Gemini replied in 16.35 seconds (00:20:56 to 00:21:13 Riyadh time), a single-file RTL HTML focus counter with CSP and localStorage persistence and zero libraries, zero correction rounds, zero fatal errors, and independent logic verification passed 8 of 8. Two smoke measurements, not a before/after comparison.

- **Auditor agreement consistency [B-K]:** Two independent auditors judge the same sample without seeing each other's verdict; their agreement rate is recorded and disagreements are settled by a written rule, not auditor seniority. Source: ChatGPT batch 1.
