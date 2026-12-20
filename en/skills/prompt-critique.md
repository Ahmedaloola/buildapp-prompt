# Prompt Critique — [shared | detailed | free] [B-K]

A critique skill used before approval: every prompt is reviewed against user intent, its readings, and its burden, not only its shape. Source: ChatGPT batch 1, after duplicate audit. All shared, detailed, free.

- **Intent-instruction gap [B-K]:** Compare what the user actually wants with what the instructions literally ask; name any gap and fix the instructions instead of leaving the model to guess. Verify by writing the intent in one line and matching every instruction to it.
- **Multiple legitimate readings [B-K]:** List the reasonable readings of an ambiguous request; if they change the outcome, ask or declare one reading, never rely on a silent one. Verify that every outcome-changing reading has a recorded decision.
- **Marginal value of instructions [C-K]:** Every instruction must prove it changes the output for the better; anything that changes nothing or repeats an existing rule is removed so it does not dilute attention. Verify by removing it and comparing before/after output.
- **User decision burden [B-K]:** Count the decisions a prompt forces on the user; take the safe default for them and declare it, asking only what truly changes the outcome. Verify by counting questions and classifying each as necessary or assumable.
- **Dead-end paths [B-K]:** Walk every path in the experience to its end; any screen or step with no exit, back, or cancel is fixed before approval. Verify with a path table where each path has an ending and an exit.
- **Terminology matching user understanding [C-K]:** One term, one meaning throughout, in the user's words rather than internal jargon; any necessary technical term is defined at first mention. Verify with a short glossary and a search for conflicting synonyms.
- **Deceptive interface patterns [A-K]:** Never trick the user: no hidden cancel, no pre-ticked consent, no wording implying the opposite of the action. The honest option is as visible as the marketed one. Verify by reviewing every consent, subscription, and deletion.
- **Gaming-resistant quality metrics [B-K]:** Never reward a single metric alone, or it will be gamed; pair each metric with a counter-metric that exposes inflation, such as speed with errors. Verify by trying to improve the metric cosmetically and checking it is caught.
- **Use-case measurement coverage [B-K]:** The measurement sample covers common, rare, and dangerous cases in declared proportions, not only the happy path. Verify with a case table against actual samples.
- **Blinded quality comparison [B-K]:** When comparing two versions, hide each version's identity from the evaluator and shuffle presentation order so neither name nor position biases the result. Verify with a recorded blinding and randomization log.
