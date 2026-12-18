# Brand & Color Engine — organized color and identity

Mandatory skill. Read before any interface, button, or brand work.
Classification: shared (web/apple/android) | detailed | free base, paid extensions marked per unit. Every unit below is tagged free or paid.

## Palette roles, not random colors — [shared | detailed | free]

Define colors by role before any screen: `primary` (main action), `surface`, `background`, `text`, `muted-text`, `border`, `success`, `warning`, `error`. One primary action color per screen; secondary actions stay neutral. Never hard-code a hex value inside a component — components read role tokens only, so a rebrand changes tokens, not screens.

## Contrast is a gate, not taste — [shared | detailed | free]

Body text contrast at least 4.5:1 against its background; large text and interactive borders at least 3:1 (WCAG AA). Check every state, not just default: disabled text, placeholder text, and text on the primary color included. A palette that fails contrast is rejected, however good it looks.

## Button colors across the five states — [shared | detailed | free]

Each state from the button/state matrix gets a deliberate color: default = primary fill; hover/pressed = one step darker, never a new hue; loading = same fill, spinner replaces label, clicks blocked; disabled = muted surface with readable reason text, never opacity alone; success/error = semantic color plus icon or text, never color alone as the only signal.

## Dark mode as tokens — [shared | detailed | free]

Dark mode is a second token set for the same roles, not inverted colors. Surfaces step up in lightness with elevation; pure black backgrounds pair with off-white text; semantic colors are re-checked for contrast on dark surfaces separately.

## Brand identity system — [shared | detailed | paid]

Paid extension: derive the palette from one brand hue with fixed saturation/lightness steps, define logo clear-space and minimum size, icon style (stroke width, corner radius), and a type scale tied to the same spacing unit. Deliver as design tokens (JSON/CSS variables) shared by web, Apple, and Android so identity cannot drift between platforms.

## Color-blind and sunlight checks — [shared | detailed | paid]

Paid extension: simulate deuteranopia/protanopia on charts and status colors; status must survive by shape, label, or position. Test the primary screen outdoors-level brightness: if the main action disappears in glare, raise its contrast or size.

Source: Ahmed's rule change 2026-12-18 — colors and design are required as an organized skill; Gemini PATCH_BATCH_01 destination restored.

## Palette by product type, before any interface — [shared | easy+detailed | free]

Before writing any interface, pick the palette for the product type: white or black with one accent color for AI products, stronger contrast and measured gradients for commerce and finance. Button, background, and border roles follow the palette-roles section above. Source: Gemini, batch 02.
