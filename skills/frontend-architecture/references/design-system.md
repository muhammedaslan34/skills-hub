# Design system
- Keep tokens (color, typography, spacing, radius, elevation, motion) and generic primitives in shared/ui or a UI package. Product-specific compositions stay in their feature.
- Reuse existing components before introducing variants. Keep tokens semantic; support theme contrast, dark mode and reduced motion where required.
- Design for keyboard access, visible focus, semantic labels, screen-reader announcements and accessible dialogs. Preserve native semantics when wrapping controls.
- Support responsive layouts, localization, RTL and long strings. Prefer logical CSS properties when appropriate; do not hardcode direction.
- Document variants and states using the existing component documentation tooling; add visual regression coverage for critical UI if useful.
- Do not perform an unsolicited redesign as part of an architecture refactor.
