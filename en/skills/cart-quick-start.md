# Five-Minute Prompt Cart Quick Start [shared | detailed | free] [B-K]

CART.md is a prompt and project-file cart, not a shopping cart.

- **One-click starter template [B-K]:** the smallest unit set needed for a first generation, ready instantly with no account or environment setup; Web, Apple, and Android paths are variants of one shared flow, not separate copies. Verify: first valid CART.md within five minutes.
- **Bulk selection with mandatory dependencies [B-K]:** picking paths from a ready tree surfaces required dependencies automatically, and the security section always enters as CART states. Verify: no broken reference after selection.
- **Diff preview [B-K]:** before approving any unit, free or paid, show what it adds to the final prompt versus the current cart. The mechanism is free even when the unit is paid.
- **Saved draft and restore [B-K]:** autosave CART.md choices and restore them after a sudden close, with inactive units clearly marked. The mechanism is free.
- **Context-size summary and undo [C-K]:** a summary bar shows file count and estimated context size with instant undo when a file is removed; on Apple it may surface as a synced widget or quick action. Verify: undo restores the file and updates the summary.
- **Unified minimal schema [B-K]:** every CART.md carries path, order, and state fields before it reaches any AI, validated against the schema on all three platforms.
- **Selection conflict resolution [B-L]:** merging two carts, local or a unit bundle, removes explicit duplicates and resolves conflicting files without losing a choice. The mechanism is free.
- **Five-minute readiness check [B-K]:** measure first-try completion of file selection plus a first prompt generation with no structural errors, and record where the user got stuck.

## First use — from cart to first result

- **Silent cart comprehension [B-K]:** a new user understands with no explanation that the cart selects prompt files, not purchases, that security is mandatory, and that the output is a prompt handed to an AI; the single visual starting point is the clearest element on the first screen. Verify: ask a first-time user what happens here and the answer matches without hints.
- **Variable-filling dread [B-K]:** never show every variable at once; required-now first, optional deferred, each with a short example and a safe default when one exists, and [TEXT_HERE] visible rather than a silent blank. Verify: first result completes without filling optional fields.
- **Cart versus ready text [B-K]:** cart selection is one thing and the composed final prompt is another; show them separately with copy acting on the output only, so the user never pastes the whole cart. Verify: what copies is the composed output alone.
- **Prompt handoff friction [B-K]:** fewest steps from output to the AI: one copy, plus a file alternative when the text is long. Variants: limited web tab [B-W] declared splitting, never silent truncation; Apple input [B-I] system paste and share; Apple app transfer [B-I] and Android transfer [B-D] native sharing with a copy kept in the cart. Verify: the full text arrives with no section lost.
- **First-result expectations [B-K]:** before sending, show what will come out, what will not, and honestly how many correction rounds to expect, with no promise of a complete result first try. Verify: the first output lands inside the stated expectation or the difference is recorded.
- **Content provenance trust [A-K]:** every unit shows its source and status: official, community, or proposed and unapproved, so unknown content is never trusted as approved. Verify: no unit without visible provenance.
- **Trust after a disappointing result [B-K]:** a weak first output has a declared repair path: what to change in the cart or variables and one directed correction round, never a restart from zero or blaming the user. Verify: recorded improvement or an explicit stop reason.

## First-use mistakes and preventing them

- **Old conversation [B-K]:** never paste a new cart into a conversation carrying a previous project's decisions; start a new conversation or explicitly declare the old context void, naming the project and cart version in the first message. Verify: the first reply names the current project, not the previous one.
- **Units split across conversations [B-K]:** never spread one cart's units across conversations that cannot see each other; one conversation per cart, and when forced to switch, paste a summary of settled decisions at the start of the next one. Verify: no contradictory decisions across conversations.
- **Different projects in one cart [B-K]:** one cart per project, with the project named in its title; a second project means a fresh cart copy, not additions on top of the first. Verify: every selected unit serves the named project.
- **First suggestion as decision [B-K]:** the AI's first suggestion is not an approved decision; show at least one alternative or the reason for the default, and execute only on the user's explicit choice. Verify: the recorded decision is the user's choice, not the model's suggestion.
- **Filename without attachment [B-K]:** naming a file in text does not mean the model saw it; attach the file itself or paste its content, and get receipt confirmed before building on it. Verify: the model quotes the attached content, not the name.
- **Redo after changing the idea [B-K]:** changing the idea mid-execution is not patched over the old output; declare what is void and what stays, and update the cart and variables before a new round. Verify: no remains of the voided idea in the output.
- **Preventing transfer and attachment mistakes [B-K]:** variants: double send on web [B-W] wait for the reply to finish before resending and mark the duplicate void; another tab [B-W] confirm the paste lands in the intended conversation tab, not another project's tab; HEIC on Apple [B-I] convert the image to a format the destination accepts before attaching; `content://` on Android [B-D] never paste the internal content link as text, share the file itself through native sharing. Verify: the content arrived once, at the right destination, in a readable format.

## Mistakes after the first result and preventing them

- **Ambiguous "change only this" [B-K]:** an edit request that never names its target changes something else; name the element, its place, and what stays untouched before executing. Verify: the diff touches only the named element.
- **Repeated element [B-K]:** an element appearing in several places is never edited by a general description; specify which instance, or that the change applies to all. Verify: the number of changed spots matches the specification.
- **Replacing a working version [B-K]:** never write over output that actually worked; keep it as is, edit a copy, and adopt the new one only after checking it. Verify: the working version stays reachable at any moment.
- **Undo cancelling later edits [B-K]:** stepping back can erase everything after it; list by name what will be undone before executing, and prefer a local fix over a sweeping rollback. Verify: no approved later edit vanished unannounced.
- **Re-running the creation prompt [B-K]:** rerunning the creation prompt instead of asking for an edit regenerates everything and loses prior edits; request an edit against the current output, referencing it. Verify: whatever was not asked to change stayed as it was.
- **Merging multiple results [B-K]:** taking parts from several outputs with no single base creates silent conflicts; pick one output as the base and merge the rest piece by piece with a declared conflict list. Verify: every merged piece has a known source and no conflict is unresolved.
- **Preventing stale-version display mistakes [B-K]:** variants: web cache [B-W] force a refresh or check the version fingerprint before judging an edit failed; Apple file preview [B-I] a preview may show an old copy, open the file itself and check its modification date; imported copy on Android [B-D] importing may create a duplicate copy, edit the original, not the imported one. Verify: what you see is truly the newest version.

## Vague user feedback turned into a decision

- **"I don't like it" [B-K]:** a rejection with no reason is never answered with a full regeneration; ask about one spot — look, content, speed, or ease of use — and change only the named spot. Verify: the reason for rejection is recorded before any change.
- **"Make it prettier" [B-K]:** a vague beautification request is translated into one named visual element before executing: colors, spacing, type, or layout, keeping content and function untouched. Verify: the diff is visual only, in the named element.
- **Yes, options [B-K]:** when the user cannot describe what they want, show two or three short numbered options to pick by number instead of repeated open questions. Verify: the decision is an option number, not a long explanation from them.
- **"I don't know" [B-K]:** not knowing is a valid decision; present the safe default with its reason, keep it reversible, and never stall work waiting for an answer they do not have. Verify: work advanced on the declared default with no obligation attached.
- **"Like that app" [B-K]:** referencing another app never means copying its design or texts; ask which part exactly is meant — flow, layout, or general feel — and build originally around that part. Verify: no asset copied from the reference.
- **"Simpler" [B-K]:** vague simplification is settled with one question: fewer elements, fewer steps, or easier words; never delete an approved function in the name of simplicity. Verify: whatever was removed or shortened is named and approved.
- **Platform-specific vague feedback [B-K]:** variants: "the page is huge" on web [B-W] pin down the intended width or zoom before changing layout; "like iPhone" on Apple [B-I] follow native system patterns without imitating one specific app's interface; Android back button [B-D] back behavior follows system expectation: one step back, never a sudden exit or lost input. Verify: every note became a named element before execution.

## Accepting and handing over the result

- **"Done" without trying it [B-K]:** looking is not acceptance; before saying done, run the main path yourself end to end and record what you actually tried and what you did not. Verify: acceptance rests on a named trial, not an impression.
- **Demo data [B-K]:** output running on demo data is ready to show, not to publish; name the visible demo data and separate it from real data before any public acceptance. Verify: no demo record appears as if real.
- **Screenshots are not delivery [B-K]:** a screenshot or recording of the output proves display, not delivery; delivery is a file or link the recipient opens and runs themselves. Verify: the recipient reached the working output, not its picture.
- **Works only with its creator present [B-K]:** output that needs its maker explaining or fixing while it runs is not ready; try it in someone else's hands, or by following its written instructions literally. Verify: the path completed with no creator intervention.
- **Trial is not permission to publish [B-K]:** the user's approval to try something is not approval to publish it publicly; ask explicitly before publishing and name where it will appear and for whom. Verify: an explicit publishing permission separate from trial approval.
- **Ready to try is not ready to publish [B-K]:** variants: `localhost` on web [B-W] a local link opens for nobody else, publishing needs a public link tried from another device; web developer session [B-W] try signed out or as an ordinary account, not with developer privileges; TestFlight on Apple [B-I] beta distribution is not a store release; APK on Android [B-D] manual install is not a Google Play release. Verify: the output's state is named precisely — trial or published, and where.

## First week after launch: reports and fixes

- **No guessing from a report [B-K]:** a "it doesn't work" report is never answered with an imagined fix; ask for reproduction steps, expected versus actual, and the app version before touching code, and if it cannot be reproduced call it unconfirmed, not solved. Verify: every fix is tied to a reproducible report.
- **Similar reports [B-K]:** reports about the same fault are grouped into one record with a counter, never opened as competing copies or closed one by one; differing environment or version stays recorded inside the group. Verify: one fault has one record with a visible reporter count.
- **Most reported first [B-K]:** fix priority follows how many are affected and how severe the impact is, not how loud one reporter is or arrival order; a fault blocking the main path outranks a much-requested cosmetic change. Verify: the fix order is justified by count and severity together.
- **Closing a report [B-K]:** a report is not closed because the fix was written, but after it reaches users and re-checking is confirmed on the published version; what has not shipped yet is "fixed, not released", not "closed". Verify: every closed report names the published version it was verified on.
- **Platform-specific first-week fixes [B-K]:** variants: web interface and server [B-W] updating the interface before the server or the reverse breaks compatibility, ship in an order that keeps old and new compatible and check both version fingerprints; phased release on Apple [B-I] enable phasing in the first week so a wide fault can be paused instead of reaching everyone; `versionCode` on Android [B-D] every fix upload carries a higher number than the previous one, or the store rejects it and users stay on the fault. Verify: the fix actually reached whoever reported it, on their platform.
