## 2025-03-01 - [ARIA Attributes on Spinners and Errors]
**Learning:** This dashboard's design pattern frequently replaces button text with visual-only spinners during async operations, and lacks ARIA properties on error containers, resulting in poor screen-reader experience.
**Action:** Always include 'sr-only' text next to loading spinners, and ensure error message containers include 'role="alert"' and 'aria-live="polite"' so screen readers can announce them.
