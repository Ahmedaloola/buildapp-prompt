# Accessibility audit — [shared | detailed | free] [B-K]

- When to read: when building or reviewing any user interface.

## Rules

1. Semantic HTML first: landmarks, headings order, labels tied to inputs, and real buttons for actions.
2. Full keyboard path with visible focus; touch targets at least 44x44; no information by color alone.
3. Contrast meets WCAG 2.2 AA; motion respects prefers-reduced-motion.
4. Test with keyboard only and a screen reader pass on critical journeys before launch.

## Forbidden

- Div-buttons, placeholder-only labels, focus traps, or contrast checked by eye only.

## Verify before done

- [ ] Keyboard-only completion of critical journeys and an AA contrast report both pass.

- Source note: Inspired by TheGoat395/Agent-Skills accessibility collection (MIT); original text.

## Post-launch additions

- **Gesture alternatives [B-K]:** a direct alternative action for dragging, long-press, and compound gestures. Verify: the task completes without the original gesture.
- **Audio content alternatives [B-K]:** equivalent text for audio instructions and alerts. Verify: the information is understood and the task completes without hearing the audio.
- **Announcing changing web content [B-W]:** ARIA live regions when important results update without a page transition. Verify: the screen reader announces the update without forcibly moving focus.
- **Apple text scaling [B-I]:** Dynamic Type: text and layout adapt to the chosen font size. Verify: content stays readable with no truncation at supported accessibility sizes.
- **Apple voice control [B-I]:** Voice Control: buttons' semantic names match their visible labels. Verify: elements operate by voice commands.
- **Android switch control [B-D]:** Switch Access: an organized scanning order with no non-functional focus points. Verify: the task completes with switch keys without touching the screen.
