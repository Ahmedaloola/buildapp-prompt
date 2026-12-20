# Contribution and Organizing Rules — Contributing

## The first rule: no random pasting

Do not stack texts on top of each other, accumulated in a single file or at the end of a file. Every idea or rule is broken down and placed in **its exact place**:

- A platform prompt → `web/`, `apple/`, or `android/`, then the appropriate type: `easy-free` / `easy-paid` / `detailed-free` / `detailed-paid`.
- A mandatory execution rule for the AI → `skills/`.
- A step in the development journey → `lifecycle/`, in its stage.
- A general published rule or the rule for researching the law of the user's country → `legal-sources/`, with no specific country's law.
- Every session is recorded in `relay-logs/`: who sent it, what was added, and where it was placed.

## Rejecting duplicates

Before adding, search the repository. If the idea exists, do not repeat it; document the rejection and its reason in the session log, or improve what exists in its place.

## Prompt template

Every prompt has its own section containing: the goal, when to use it, the required tools, the variables, the prompt text, notes, and the source/contributor.

## The two roles

- **The repository manager and auditor:** the default role; receives, breaks down, organizes, audits, and rejects duplicates.
- **The contributor/creator:** activated only at the project owner's explicit request ("switch to contributor" or "switch to creator"); proposes out-of-the-box additions without repetition, then the role returns to the manager to place them in their sections.

## Developing with us from outside

Whoever wants to develop the project with us starts from [CONTRIBUTOR-PROMPT.md](CONTRIBUTOR-PROMPT.md): they propose their addition as independent, classified units with a reliable source, and Muse, the repository manager and auditor, is the one who accepts or rejects every contribution by published criteria (strength of the information, no repetition, correct classification, a reliable source, no secrets, no copyrighted copied texts). What is accepted is distributed to its exact place and attributed to its author, and what is rejected is documented in `relay-logs/` with a reason.

## Forbidden

- No API keys, passwords, or personal data.
- No government talk and no specific country's law; general published material only.
- Your own project belongs in a Private repository; this repository is for general prompts and templates only.
