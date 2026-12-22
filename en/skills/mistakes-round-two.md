# Mistakes Round Two [shared | detailed | free] [A-K]

## Understanding non-programmers
1. General complaint as requirement: "fast and easy" is unmeasurable; turn every adjective into measurable behavior confirmed by a real example.
2. Commercial analogy transfers shape not business logic; analogy is general inspiration only, extract every entity lifecycle step by step.
3. Approving everything to please; classify first launch and later stage with clear technical and operational effect.
4. Silence as confirmation: may mean fatigue or misunderstanding; explicit short confirmation in small points for core decisions.
5. Everyday terms with different meanings; a project dictionary linking every name to its definition and limits.
6. Contradictory answers across the session; conflict check at every new decision, resolved before updating.
7. Financial or security logic from a vague answer; realistic options to decide, never guessing.

## Questions
8. Double question answered in one part; one decision per question with a short reason.
9. Re-asking implicitly answered things; tag inferred and stated, never re-ask except on contradiction.
10. Questions in developer language; translate to what the user sees and what if delayed or failed.
11. No what-we-do-not-want question; explicit out-of-scope-now per stage.
12. Late questions after architecture; entities, relations, and permissions before screens and details.
13. Fully open question; two or three realistic options with when each fits, plus a custom option.

## Design and screens
14. Copying Web literally to phone; phone flow and touch first, then expand for large screens.
15. Missing screen states; no screen approved without empty, loading, error, and complete.
16. Fixed direction breaking Arabic/English; flexible directional layout with verified directional icons.
17. Screen with many goals; one primary goal, secondaries in clear paths.
18. Faint contrast; clear color system for light and dark with small-text testing.
19. Keyboard covering input or send; mobile response and Web keyboard navigation and shortcuts.
20. Buttons without unified language; an interface dictionary for actions and warning and confirmation messages.

## Data and logic
21. Local device time for sensitive events; store and compare in reference time, display in user time.
22. Repeating a sensitive operation on weak connection; a unique operation ID preventing retry duplication.
23. Sync without conflict policy; explicit rule per entity newest, server, or manual merge.
24. Computed values in multiple places; one source of truth and one update path.
25. Hard deletion breaking linked records; deletion policy per entity with historical and operational fate.
26. Testing ideal data only; minimum and maximum limits tested at low, high, and empty.

## Security and privacy
27. Hiding a button as protection; interface is experience only, identity and permission verified at every sensitive operation.
28. Early permissions in one batch; permission in its action context with direct benefit and a refusal alternative.
29. Leaks in error messages and logs; safe understandable messages and sensitivity sanitized before logging.
30. Session surviving password change or permission withdrawal; lifecycle, old-session revocation, sign out everywhere.
31. Collection without purpose, retention, or deletion; document type, reason, duration, access and deletion mechanism.

## Publishing and operation
32. Platforms as duplicated copies; a checklist per platform for permissions, review, compatibility, deep links.
33. Update breaking old versions; compatibility strategy and when update or warning is required.
34. Deep links losing the path; routes per main screen and a fallback without the app installed.
35. Publishing without rollback; rollback or quick-disable plan before approving a release.
36. Fixed measurements clipping edges; safe areas and flexible units, no rigid interactive dimensions.

## Cost
37. Heavy feature without return; tie operational cost to a justified use case or controlled limit.
38. Consumption without ceilings; rate limits, early alerts, and protection ceilings before real operation.
39. Raw media inflating storage and transfer; size limits, formats, and compression by actual need.
40. Mixing one-time build with monthly operation; separate founding from recurring and tie growth to users and usage.
41. Future reserve features; build the current stage with clean extension points, nothing unrequested.
