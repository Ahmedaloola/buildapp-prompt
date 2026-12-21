# Every Screen and Device [shared | detailed | free] [B-K]

An app is built for every screen, not one device, unless the user explicitly says otherwise. Central rule: never design by device name; design by the space actually available inside the window right now, input method, viewing distance, orientation, density, and safe areas. A window shrinks through split screen, folding, or desktop resizing even when the device itself never changes.

## Official size boundaries

- Android splits window width into Compact under 600dp, Medium 600 to under 840dp, Expanded 840 to under 1200dp, Large 1200 to under 1600dp, then Extra Large. Height: Compact under 480dp, Medium 480 to under 900dp, Expanded at 900dp and above. Source: https://developer.android.com/develop/adaptive-apps/guides/use-window-size-classes
- Apple decides layout by Size Classes, not device type or orientation, respecting Safe Areas. Source: https://developer.apple.com/design/human-interface-guidelines/layout
- Windows: Small up to 640px, Medium 641 to 1007px, Large 1008px and above, in effective units that account for density. Source: https://learn.microsoft.com/windows/apps/design/layout/screen-sizes-and-breakpoints-for-responsive-design
- On the web, never copy famous device sizes; add a breakpoint when the content itself starts breaking, and use Container Queries for reusable components. Sources: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Media_queries and https://web.dev/learn/design/media-queries

## Phones

- One column, bottom or simple navigation, clear content priority; small width never means deleting features.
- Respect notches, curved edges, and the gesture bar through safe areas; on the web, `env(safe-area-inset-*)`.
- Touch targets: Android at least 48x48dp, Apple 44x44pt by default, web.dev around 48px with roughly 8px between targets. Sources: https://developer.android.com/guide/topics/ui/accessibility/views/apps-views and https://developer.apple.com/design/human-interface-guidelines/accessibility and https://web.dev/articles/accessible-tap-targets
- Support portrait and landscape, especially low landscape height; never lock orientation without a functional reason.
- Never rely on hover; detect pointer type: coarse for touch, fine for mouse, none when keyboard-only.

## Foldables

- The outer screen is a Compact phone; the inner screen is Medium or Expanded by actual width, not device name.
- Continuity is mandatory: folding, unfolding, rotating, and split screen never lose state or restart the experience.
- Track hinge position and state; never place important text or buttons over the fold line. Source: https://developer.android.com/develop/adaptive-apps/guides/foldables/make-your-app-fold-aware
- Tabletop posture: content or video in the top half, controls in the bottom. Book posture: two pages, or list and detail side by side.

## Tablets

- Never stretch the phone interface; redistribute space: list and detail side by side when wide and one screen when narrow, a feed becoming a grid, or main content at two thirds with a supporting pane in the rest. Source: https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts
- A side navigation rail usually beats a bottom bar; support touch, pen, mouse, keyboard, and split screen, since a tablet may show your app in a very narrow window.
- Cap text and dialog widths so lines never grow uselessly long.

## Laptops and PCs

- Design for a resizable window, not only full screen; test narrow, short, and ultrawide windows.
- Mouse and keyboard: hover, right click, scroll wheel, shortcuts, drag and drop, and every function reachable by keyboard with clear focus.
- Higher density than phones is allowed, without shrinking targets so far that touch laptops suffer.
- Logical units (CSS px, dp, pt), never physical pixels, and multi-size images chosen by display width and density.

## TV

- A far-viewing interface: larger text, elements, and contrast, less content per screen.
- No touch; remote or gamepad navigation, every interactive element reachable in four directions with always-clear focus. Sources: https://developer.android.com/develop/adaptive-apps/guides/tv/build-adaptive-apps-for-tv and https://developer.apple.com/design/human-interface-guidelines/designing-for-tvos
- A safety margin near 5% around edges for screen cropping, landscape design without unintended black bars.
- Minimize typing and text search; regular rows and grids, a predictable back button, and a logical focus start that never moves on its own.

## Gaming screens

- Never assume 16:9 only; think in ranges from 21:9 through 1:1 to 9:21, without stretching the image or distorting circles. Source: https://developer.android.com/games/develop/multiplatform/letterboxing
- HUD elements near safe edges, away from notch and hinge, and capped menu widths instead of stretching across an ultrawide screen.
- The game is completable start to finish by gamepad or keyboard and mouse when available, never forcing touch in menus.

## Watches

- A watch is not a shrunken phone: one or two core tasks done in seconds, information read at a glance. Sources: https://developer.android.com/design/ui/wear/guides/get-started/design-for-wearables/principles and https://developer.apple.com/design/human-interface-guidelines/designing-for-watchos
- A round screen has roughly 22% less interface area than a square one; design round-first. Touch targets: Wear OS 48x48dp generally, Apple 44x44pt.
- The digital crown or bezel scrolls precisely without a finger covering the screen, with a clear touch alternative.
- Actionable notifications and tiles instead of opening a full app, shallow navigation, black background and simple graphics for battery, and offline or slow-connection operation.

## Tiny screens such as a keyboard screen

- Official examples: monochrome OLED screens at 128x32 and 128x64. Sources: https://docs.qmk.fm/quantum_painter and https://docs.qmk.fm/features/st7565
- No full app interface here: one piece of information or two states at most (current layer, connection, battery, typing mode, a large icon).
- Clear pixel font, monochrome contrast, understandable abbreviations; no paragraphs, long lists, or fine graphics.
- Input is keys, a knob, or physical buttons, never touch; every state is understood without interaction, updating only when state changes.

## Any future screen — decision algorithm

For an unknown device, ask or infer: window width and height in logical units and aspect ratio, viewing distance, input method (touch, mouse, pen, keyboard, remote, gamepad, crown, voice, gestures), whether the screen is round, folded, notched, or partly obscured, whether orientation is fixed and the window splits or resizes, density and the user's font size, and the one task that must appear instantly versus what hides behind navigation or scrolling. Then pick a pattern: one column, list-detail, feed, supporting pane, remote focus grid, game HUD, or a one-glance card.

## Verification condition

Never say "works on every screen" before testing: narrowest width, shortest height, landscape, split screen, fold and unfold, user font enlargement, keyboard only, remote or gamepad when needed, safe areas, and an ultrawide screen. No clipping, no overlap, and no untappable button on any targeted size.
