# Batch Two: Practical Implementation [shared | detailed | free] [B-K]

Six units above batch one making the app fit for daily use on Android, Apple, and Web without broken layout, exploded free limits, or vendor lock-in.

## 1. Separate design tokens

- Contains: design/tokens.schema.json with mandatory fields (light and dark surfaces, minimum contrast, corners, spacing, font weights, motion scale), design/tokens.json as the active identity replaceable without touching logic, a converter generating Web variables and Android and Apple constants, and a ban on random hard colors inside components.
- Steps: tokens.json is the single source of truth with a check rejecting hard colors or spacing outside it, seed linked to a token reader at build, theme switching by replacing the file while semantic role names stay, and dark and glass as options defined inside tokens, not exceptions.
- Tells the user: "Separated look from programming; we change the whole identity with one file without breaking a button or screen."
- Verify: replacing tokens.json changes colors and corners across all three platforms at once with no screen edits, and the check fails on a leaked hard color.

## 2. Real responsiveness for every screen

- Contains: unified breakpoints narrow phone under 600, tablet or foldable 600-1023, wide 1024 and above; real navigation switching bottom for phone, side or master/detail split for tablet, multi-column with a max container for wide; minimum 44-48 touch and no horizontal stretch or safe-area clipping.
- Steps: a useViewportTier measure reading container dimensions, not device name; an AdaptiveShell container switching navigation by tier; top and bottom safe areas and max-width with balanced margins; no fixed ratios breaking long texts.
- Tells the user: "Redistributes menus and columns by screen; phone rests the thumb and wide uses the space."
- Verify: three sizes change navigation mode with no overlap or unintended horizontal scrolling.

## 3. Five screen states

- Contains: a ScreenStates container: loading with a size-matching skeleton, empty with message and first action, error with simplified cause and retry button, ready with content, offline with a status bar and what works without network; no blank screens; offline linked to a later-save queue when needed.
- Steps: a unified ViewState type per screen, refusing to close a screen that does not pass the five or bind the container, a manual switching test per state, and unified error and offline texts in a short dictionary.
- Tells the user: "Every screen knows how to act if the net drops, data is empty, or an error happens, instead of hanging or going blank."
- Verify: activating the five in a test screen shows their interfaces and the retry button works without hanging.

## 4. Free-limit budget

- Contains: config/quota-budget.json with estimated ceilings for reads, writes, storage, sign-in, builds, and publishing; default consumption cache-first, fewer unfiltered queries, image compression before upload; warnings at 70% and 90% and a maximum-saving mode stopping unnecessary background loads.
- Steps: a light estimated counter in the data layer by session and day, mandatory limit, pagination, and caching for any list before approving a feature, a simple consumption indicator in settings or preview, and a build-report warning near free publishing exhaustion.
- Tells the user: "Arranges the app to save and warn you before free limits, so it never stops suddenly or opens a bill."
- Verify: simulating over 90% activates saving, blocks excess background queries, and shows a clear warning.

## 5. Switchable provider layer

- Contains: src/adapters/ contracts for sign-in, data, storage, and sync; a free or local default implementation and at least one alternative proving switchability; no provider SDK imports inside screens and components.
- Steps: all network, sign-in, and files behind the four interfaces, provider chosen by one PROVIDER_PROFILE config variable without changing function names, a check banning provider packages outside adapters, and a contract test matching the alternative's core behavior.
- Tells the user: "If a free company changes terms or closes, we switch providers from one setting without rebuilding."
- Verify: switching PROVIDER_PROFILE to the alternative runs reads and writes with no interface file edited.

## 6. Change impact map

- Contains: artifacts/impact-map.json linking a file to its importers, screens, and covering smoke tests; risk classes low single component, medium data or tokens, high contracts or permissions or routing; and a do-not-touch list except on explicit request.
- Steps: scripts/impact-map.mjs builds the import graph after every successful build, read the map before any edit and declare impact scope in one line before code, high risk needs explicit confirmation and full permission and smoke reruns, and warn on touching outside the declared scope.
- Tells the user: "Before editing any button I identify affected pages so I never fix one thing and break three."
- Verify: editing a shared adapter file shows high, lists its screens and tests within seconds, and blocks completion without rerunning tests.
