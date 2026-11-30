# design.md

Format for `<docs>/project/design.md` (`<docs>` is the Seny docs root): the **one** design document of the app. It holds the design system and every screen, so epics never write their own: a story points to its section (`Design: ../../project/design.md#screen-hero`). Be concrete: values, names and states, not adjectives. Omit sections that don't apply; only for apps with UI.

- New app: written by `/seny:plan project` from `product.md` and `architecture.md`, with the design skills installed (`frontend-design`, `web-design-guidelines`, `vercel-react-native-skills`, …).
- Existing code: written by `/seny:research project` **as it is**: the tokens, components and screens that really exist. If there is no coherent system, say so instead of inventing one; a target goes under **In transition**.
- Later epics that add screens **add sections here** (an app-wide change: proposed in the epic's spec, written after my yes).

```markdown
# Design

Status: <draft | approved (YYYY-MM-DD)>
Platform: <web | mobile | both>
References: <links, screenshots, Figma, or "none">
Mockups: <`mockups/` (HTML, one per key screen) | none>

## Direction
<3–5 lines: personality, tone, what it must feel like, what to avoid>

## Tokens
Semantic names, mapped to the theme in <path to Tailwind / NativeWind config>.
| Token | Light | Dark | Use |
|---|---|---|---|
| color.bg | | | app background |
| color.surface | | | cards, sheets |
| color.text | | | body text |
| color.text-muted | | | secondary text |
| color.primary | | | main actions |
| color.danger | | | destructive actions, errors |
| color.border | | | dividers, inputs |

## Typography
| Role | Family | Size / line height | Weight |
|---|---|---|---|
| display | | | |
| title | | | |
| body | | | |
| caption | | | |

## Spacing, radius, elevation, motion
<scale (e.g. 4-pt grid), radius steps, shadows; durations, easing, what animates; reduced motion behaviour>

## Base components
| Component | Variants | States | Location |
|---|---|---|---|
| Button | primary, secondary, ghost, danger | default, hover/pressed, focus, disabled, loading | `components/ui/Button` |

## Navigation map
<every screen or page section and how you reach it: a tree or a numbered list; on the web, the routes>

## Screens
### screen-<name>
- Purpose: <one line> · Epic: <slug>
- Layout:
  ```
  ┌───────────────────────┐
  │ header                │
  │ [ list of items     ] │
  │ [ primary action    ] │
  └───────────────────────┘
  ```
- Components: <which, in which order>
- States: loading · empty (with copy) · error (with copy and recovery) · success
- Responsive (web) / platform (mobile): <breakpoints; safe areas, keyboard, iOS vs Android, gestures>
- Copy: <labels, buttons, empty and error messages, in the product's language>

## Flows
<the main user flows as numbered steps across screens, including the unhappy path>

## Accessibility
- AA contrast for every text/background pair (4.5:1 text, 3:1 large text and UI)
- Visible focus and focus order (web); labels and roles (mobile)
- Touch targets ≥ 44×44 pt (iOS) / 48×48 dp (Android)
- Dynamic type and 200% zoom without breaking layouts
- Reduced motion respected

## In transition
<existing code only, while the design moves to a target: area, from, to, rule for new screens>
```

**Mockups** (optional, when I ask for them or accept the offer): one self-contained HTML file per key screen in `<docs>/project/mockups/screen-<name>.html`, using the tokens above, so the design can be reviewed by looking at it. Not production code; never imported by the app.
