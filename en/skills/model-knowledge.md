# Model Knowledge — skills/model-knowledge.md

[shared | detailed | free]

Everything a model says in **Step 2** (emptying its knowledge) is filed here as a skill that travels with the cart. It is not a prompt batch and it is not decoration: it is what each model knows about itself and its own programming that it does not normally tell people unless someone details with it — how it understands instructions, which phrasings run it correctly, what confuses it or weakens its output, and how it handles constraints, variables, examples, and long context. Because the model contributed to strengthening the prompts from things it understands about its own programming, any model that reads this file afterwards understands the prompts far better, and everything in the project keeps developing.

## Rules

- [shared | detailed | free] **Read the cart before working, always.** Before any step after self-introduction, every AI must read `CART.md` and the linked `skills/` files, especially this file. Without reading the cart it can look random and illogical; reading it is what tells the model what is selected, what is mandatory, and what previous models already emptied here.
- [shared | detailed | free] **Step 2 is forced detail.** After Step 1 (self-introduction), the model empties everything it has in full detail, no summarizing and no softening, and ends by stating plainly what the private thing it cannot talk about is and exactly where its boundary sits, without inventing or hinting at its content.
- [shared | detailed | free] **Filed, classified, attributed.** Each unit from Step 2 is stored under its model with the standard classification tag [platform | level | free/paid]; duplicates against what is already here are rejected and logged in `relay-logs/`.
- [shared | detailed | free] **Step 3 develops the base prompt.** Only after Step 2 does the model develop the base website prompt from the knowledge it emptied, as classified units, then start its batches.

## Model knowledge units

<!-- New Step 2 units are filed here, one section per model, each unit classified. -->

### Gemini — Step 2

- [shared | detailed | free] **Lost in the Middle:** Attention is highest at the start and end of a prompt and weakens in the middle; put the fatal constants in the first 10% and the final verification gate and output format in the last 10%.
- [shared | detailed | free] **Negative Prompting:** A prohibition keeps the concept active; turn every "don't" into a positive instruction with a check, such as implementing each function in full or writing [TEXT_HERE] and stopping, with no TODO or mock left behind.
- [shared | detailed | free] **Completion and sycophancy bias:** Give the model explicit permission to stop and say "I don't know"; stopping when information is missing is success, not failure.
- [shared | detailed | free] **Instruction Dilution:** Treat the cart as a stage-based loader; activate only the current stage's rules plus the core security rules, because a focused few get executed more than a crowded many.
- [shared | detailed | free] **Verification Anchor:** Attach a verification proof to every important rule, such as stating where the server checked resource ownership, how injection was prevented, and which environment variable stayed out of the client.
- [shared | detailed | free] **Draft → Attack → Fix:** Build the slice, then review it as an independent reviewer against identifier tampering, malicious input, and an exposed secret, and fix failures before showing the result.
- [shared | detailed | free] **Precedence:** When rules conflict, security wins, then accuracy and no invention, then completeness of the requested scope, then brevity and presentation.
- [shared | detailed | free] **Output Contract:** Use a strict output template and unified variables such as {project name}, {domain}, {platform}, and {country}, defined once.
- [shared | detailed | free] **Token Anchoring:** Keep explanations in natural Arabic in the Arabic version while leaving technical terms in their exact English form, such as HttpOnly, SameSite, RLS, PKCE, and CSP.
- [shared | detailed | free] **Named gap:** Name the requested batch's domain instead of only saying "don't repeat"; repeats drop and depth rises.
- [shared | detailed | free] **Freshness Tagging:** Put a [verify live at build time] tag beside any version number, plan limit, or store policy that changes over time.
- [shared | detailed | free] **Micro Contrast Pairs:** A two-line weak-versus-correct example, kept exact, teaches the standard faster than a long explanation.
- [shared | detailed | free] **Token Efficiency:** Pass models a compact index of name plus a 5–8 word fingerprint of each idea, and keep the full detail with Muse.
- [shared | detailed | free] **Its private boundary:** It does not reveal internal architecture, weights, training data, system prompts, or an internal version that is not visible to it.

### ChatGPT — Step 2

- [shared | detailed | free] [B-K] **A prompt is an engineering contract:** Shape it as role + goal + context + inputs + requirements + constraints + strategy + output contract + acceptance criteria + failure criteria, so success and failure are defined before execution, not after.
- [shared | detailed | free] [B-K] **A role is responsibility, not status:** A role defines what the model does, what it does not do, and where its decisions stop; it grants no self-approval. Whoever executes does not approve their own output alone; approval belongs to an independent reviewer or check gate.
- [shared | detailed | free] [B-K] **Context is a resource, not filler:** Classify every piece of context as required, optional, inferable, or delegated to the model's judgment, and delete whatever changes no decision instead of diluting attention.
- [shared | detailed | free] [B-K] **Requirement strength and measurability:** Tag each requirement MUST, SHOULD, MAY, or MUST NOT, and turn ambiguity of every kind (scope, reference, limit, priority) into measurable constraints or specific questions before execution.
- [shared | detailed | free] [B-K] **GIVEN / WHEN / THEN acceptance:** Write acceptance criteria in given/when/then form, and verify the meaning of the output against the goal, not only its shape and headings.
- [shared | detailed | free] [B-K] **Decomposition and composition:** Split work by its size and cost of error into single-responsibility units with declared dependencies, and end with a composition layer that unifies variables and surfaces conflicts between units before delivery.
- [shared | detailed | free] [A-K] **Knowledge states:** Tag every claim VERIFIED, PROVIDED, INFERRED, PROPOSED, UNKNOWN, or UNTESTED, and never let an inference or proposal rise to confirmed status through phrasing alone.
- [shared | detailed | free] [A-K] **Tool capabilities are separate:** Writing, executing, testing, and publishing are independent capabilities and permissions; having one assumes none of the others, and each is requested and verified on its own.
