---
name: tabs-skill
description: Tabs component styling specification for product UI. Use when Codex needs to create, update, review, or verify tab navigation, tab bars, segmented tab-like navigation, or selected/unselected tab states that must follow the 40px-height tabs visual standard.
---

# Tabs Skill

## Core Rule

Implement tabs as a compact 40px-high navigation control with vertically centered text, a fixed selected underline, and count-based distribution behavior.

## Required Specs

- Container height: `40px`.
- Container horizontal padding: `18px` on both left and right.
- Tab text: `15px` font size, `1.2` line height, `bold` font weight.
- Text alignment: vertically center the text within the 40px tab area.
- Unselected tab color: `#333333`.
- Selected tab color: `#E62828`.
- Selected underline: `4px` high and `30px` long.
- Underline position: centered under the selected tab text.
- Text-to-underline vertical gap: `7px`.

## Layout Rules

- When there are fewer than `5` tabs, support two distribution modes:
  - Equal-spacing mode: keep each tab at content width and make every gap equal within the padded content area, including the space before the first tab, between tabs, and after the last tab. For `4` tabs, this means `5` equal gaps.
  - Equal-area mode: give each tab an equal-width area across the container.
- When there are more than `5` tabs, set the horizontal gap between adjacent tabs to `24px`.
- More than `5` tabs must support horizontal scrolling.
- Do not shrink tab text to force all tabs into one viewport when there are more than `5` tabs.

## Implementation Guidance

- Keep the tab hit area at `40px` high even when the underline is present.
- Treat the underline as part of the selected state, not as an item border that changes the full tab width.
- Center the underline relative to the tab label, not the full tab container, unless the design explicitly requires equal-width tabs.
- Preserve these measurements exactly before adding project-specific spacing around the tabs.
- Match the existing codebase style and component structure when integrating into an existing project.

## CSS Pattern

Use this as a reference pattern and adapt names to the local project:

```css
.tabs {
  display: flex;
  height: 40px;
  padding: 0 18px;
}

.tabs--equal-spacing {
  justify-content: space-evenly;
}

.tabs--equal-area .tab {
  flex: 1 1 0;
}

.tabs--scroll {
  gap: 24px;
  overflow-x: auto;
  white-space: nowrap;
}

.tabs--scroll .tab {
  flex: 0 0 auto;
}

.tab {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 40px;
  color: #333333;
  font-size: 15px;
  font-weight: 700;
  line-height: 1.2;
}

.tab.is-active {
  color: #E62828;
}

.tab.is-active::after {
  content: "";
  position: absolute;
  left: 50%;
  bottom: 0;
  width: 30px;
  height: 4px;
  transform: translateX(-50%);
  background: #E62828;
}
```

If the text-to-underline gap is not `7px` with `bottom: 0`, adjust the tab's internal layout or underline offset while preserving the overall `40px` tab height.

## Verification Checklist

- Confirm the rendered tab control is exactly `40px` tall.
- Confirm the tabs container has `18px` left and right padding.
- Confirm tab labels render at `15px / 1.2` with bold weight.
- Confirm unselected labels use `#333333`.
- Confirm selected label and underline use `#E62828`.
- Confirm the active underline is `30px` wide and `4px` high.
- Confirm the vertical gap between selected text and underline is `7px`.
- For fewer than `5` tabs in equal-spacing mode, confirm the leading, middle, and trailing gaps are equal.
- For fewer than `5` tabs in equal-area mode, confirm every tab occupies an equal-width area.
- For more than `5` tabs, confirm tab gaps are `24px` and horizontal scrolling works.
