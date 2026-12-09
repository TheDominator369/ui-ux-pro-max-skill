---
name: ui-ux-pro-max
description: UI/UX design intelligence for web, mobile, and desktop. Use when designing, building, reviewing, or fixing interfaces.
---

# UI/UX Pro Max

Use this skill for UI structure, visual design decisions, interaction patterns, responsive design, accessibility, animation, and implementation review.

## Workflow

1. Identify the product, audience, platform, and framework.
2. Establish a visual direction and design system: style, palette, typography, spacing, elevation, and interaction behavior.
3. Search or reason across relevant guidance domains: style, product, color, typography, landing, UX, charts, icons, GSAP, React, web, and the detected stack.
4. Implement the interface using existing project conventions.
5. Before delivery, verify accessibility, responsive behavior, focus states, loading/error/empty states, contrast, touch targets, reduced motion, and text resilience.

## Priority Rules

1. **Accessibility:** 4.5:1 text contrast, meaningful alt text, keyboard navigation, visible focus, and ARIA labels.
2. **Touch and interaction:** 44×44px minimum targets, adequate spacing, and clear feedback.
3. **Performance:** optimize media, reserve layout space, avoid layout thrashing, and minimize unnecessary JavaScript.
4. **Style selection:** match the product and audience; keep visual language consistent.
5. **Responsive layout:** mobile-first, no horizontal overflow, and no fixed-width assumptions.
6. **Typography and color:** readable base text, 1.5 line-height, semantic tokens, and sufficient contrast.
7. **Animation:** purposeful, interruptible, platform-appropriate, and respect `prefers-reduced-motion`.
8. **Forms and feedback:** visible labels, inline errors, helper text, and preserved user input.
9. **Navigation:** predictable back behavior, deep links, clear hierarchy, and a compact bottom nav if applicable.
10. **Charts:** legends, tooltips, accessible colors, and no meaning conveyed by color alone.

## Before Delivery

- [ ] No emoji are used as interface icons; use SVG icons.
- [ ] Clickable elements have pointer cursors.
- [ ] Hover and focus provide clear feedback.
- [ ] Keyboard focus is visible and logical.
- [ ] Light-mode text remains readable against all surfaces.
- [ ] Responsive layouts are checked at narrow, tablet, desktop, and wide widths.
- [ ] Labels, chips, badges, URLs, and dynamic text can wrap safely.
- [ ] Loading, success, error, empty, and disabled states are designed.
- [ ] Motion respects reduced-motion preferences.
- [ ] Content is not clipped or horizontally overflowing.

## Implementation Guidance

- Reuse existing components and semantic design tokens before creating new ones.
- Prefer small, composable components and preserve application behavior.
- Use the stack already in the repository; do not introduce a framework unless requested.
- Use design-system or project-specific overrides before general guidance.
- Do not install software or modify the operating system unless explicitly asked.
- Never fabricate database-backed design results when official search data is unavailable.

## Prompt Template

```text
Using UI/UX Pro Max, build or refine:
- Product: <product>
- Audience: <audience>
- Platform: <web/mobile/desktop>
- Stack: <framework>
- Desired style: <visual direction>
- Constraints: <constraints>

First inspect the project. Then create a coherent design system, implement the interface using existing conventions, and verify accessibility and responsiveness before summarizing changed files.
```
