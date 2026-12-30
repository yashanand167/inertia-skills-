
# 01. Spacing Systems

## 1.1 Understanding Existing Spacing Tokens

Before making any spacing changes, inspect the application's existing design system.

- Look for spacing tokens in theme files, design-system packages, shared constants, and styling utilities.
- Inspect existing screens and reusable components to understand established spacing conventions.
- Identify whether spacing values are centralized or defined locally.
- Reuse existing tokens wherever possible.
- Do not introduce a competing spacing system into an application that already has one.
- Do not assume that an application follows a 4-point or 8-point spacing grid.

If no spacing system exists:
1. Inspect multiple screens rather than inferring the system from a single component.
2. Identify recurring spacing values and their purposes.
3. Group related values into a coherent scale.
4. Introduce tokens only when they provide meaningful consistency.
5. Avoid large-scale refactoring solely to enforce a newly introduced scale.

## 1.2 Spacing Scales and Consistency

Spacing should establish predictable relationships between interface elements.

- Use consistent spacing for elements serving similar purposes.
- Use smaller spacing for closely related elements.
- Use larger spacing to separate distinct content groups.
- Maintain consistent horizontal screen insets where appropriate.
- Maintain predictable vertical rhythm across repeated components.
- Avoid introducing arbitrary values without a visual or functional reason.
- Allow exceptions when the composition genuinely requires them.

Consistency does not mean applying identical spacing everywhere. Different relationships require different amounts of space.

Avoid:
- Using the same spacing value between every element.
- Introducing a new spacing value for every component.
- Creating excessive spacing tokens with negligible differences.
- Changing global spacing tokens to solve isolated layout problems.

## 1.3 Padding vs Margin

Understand the distinction before choosing between them.

### Padding

Padding controls the space inside a component, between its boundaries and its content.

Use padding for:
- Card interiors.
- Button touchable content.
- Input fields.
- Modal and bottom-sheet content.
- Container insets.
- Component-level breathing room.

### Margin

Margin controls the space outside a component, separating it from neighbouring elements.

Use margin when:
- A component requires separation from surrounding content.
- A component has an intentional external offset.
- A layout requires spacing that should not be part of the component's internal dimensions.

### Decision Rules

- Prefer parent-controlled layout spacing when the parent owns the relationship between children.
- Prefer component padding when the component owns its internal content spacing.
- Avoid adding margins to individual children when a parent `gap` or layout arrangement would express the relationship more clearly.
- Avoid using padding to simulate external separation.
- Avoid using margins to compensate for incorrectly sized containers.
- Consider how margins interact with flex layouts and surrounding components.

Do not mechanically replace every margin with padding or vice versa. Choose based on layout ownership and intended behaviour.

## 1.4 Gap vs Margin

React Native supports `gap`, `rowGap`, and `columnGap` in Flexbox layouts.

Prefer `gap` when:
- Multiple sibling elements need consistent separation.
- A component contains repeated elements.
- A layout uses wrapping rows or columns.
- Spacing belongs to the parent-child relationship rather than an individual child.

Use individual margins when:
- A specific child requires unique separation.
- The design intentionally uses asymmetric spacing.
- A component needs external separation independent of its siblings.
- The layout requires a specific offset that cannot be expressed clearly through parent spacing.

Considerations:
- `gap` affects spacing between children, not the container's outer edges.
- Use container padding when the layout also requires internal edge spacing.
- Avoid combining parent `gap` with child margins without understanding their cumulative effect.
- Check wrapping behaviour and supported React Native versions.
- Do not introduce unnecessary spacer components to simulate simple gaps.

## 1.5 Nested Spacing and Cumulative Whitespace

Nested layouts can unintentionally accumulate padding and margins.

For example:
- A screen container adds horizontal padding.
- A card adds additional horizontal padding.
- A nested component adds another layer of padding.

The result may be unnecessarily narrow content.

Refinement rules:
- Inspect the complete parent-child hierarchy before changing spacing.
- Understand which component owns each spacing responsibility.
- Avoid duplicating insets across nested containers.
- Preserve intentional component isolation.
- Do not remove internal component padding simply because the parent also has padding; first understand their different purposes.
- Prefer fixing the source of excessive spacing rather than applying negative margins as compensation.

Check cumulative spacing in:
- Nested cards.
- Forms inside modals.
- Lists inside padded containers.
- Bottom sheets containing multiple sections.
- Scrollable content with internal wrappers.
- Navigation layouts with nested headers.

## 1.6 Horizontal and Vertical Spacing

Horizontal and vertical spacing often serve different purposes.

### Horizontal Spacing

Consider:
- Consistent screen insets.
- Alignment of content across sections.
- Spacing between icons and labels.
- Button groups and action rows.
- Text and image relationships.
- Grid columns and horizontal lists.

### Vertical Spacing

Consider:
- Hierarchy between headings and descriptions.
- Separation between sections.
- List-item rhythm.
- Form field grouping.
- Header-to-content transitions.
- Bottom action placement.

Rules:
- Align related content to consistent horizontal anchors.
- Avoid arbitrary horizontal offsets to compensate for incorrect alignment.
- Use vertical spacing to distinguish related and unrelated content.
- Do not create excessive vertical gaps simply to fill available screen height.
- Ensure repeated elements maintain consistent rhythm without becoming visually monotonous.

## 1.7 Fixed vs Dynamic Spacing

Not every spacing value should be fixed, and not every layout should be proportional.

### Fixed Spacing

Appropriate for:
- Design-system tokens.
- Component insets.
- Icon-to-label spacing.
- Repeated list-item gaps.
- Consistent control padding.

### Dynamic Spacing

Appropriate when:
- Content length varies.
- Screen dimensions affect composition.
- Available space changes with device or orientation.
- Keyboard visibility changes available viewport space.
- Components need to adapt to accessibility font scaling.

Prefer content-driven layouts over arbitrary fixed heights.

Avoid:
- Using screen-height percentages for every vertical gap.
- Using large fixed spacer views to push content toward the bottom.
- Assuming all devices have identical usable screen dimensions.
- Using fixed heights that clip text or dynamic content.
- Making spacing proportional when a stable design token is more appropriate.

Use `flex`, `flexGrow`, `flexShrink`, `minHeight`, `maxHeight`, and content-driven sizing where they better express the intended behaviour.

## 1.8 Intentional Asymmetry

Perfect symmetry is not always good design.

- Allow different spacing values when visual composition requires them.
- Account for unequal content lengths and component dimensions.
- Consider optical alignment rather than relying exclusively on mathematical alignment.
- Preserve intentional offsets in illustrations, icons, and editorial layouts.
- Avoid forcing every section into identical margins when the design intentionally uses different content widths.

However, asymmetry must be deliberate rather than the result of inconsistent styling.

## 1.9 Screen-Level Spacing

Screen-level spacing should establish a coherent composition.

Consider:
- Consistent horizontal content insets.
- Header and content separation.
- Section-to-section rhythm.
- Scrollable content padding.
- Bottom navigation clearance.
- Fixed action areas.
- Safe-area insets.

Avoid:
- Repeating screen padding inside every nested component.
- Adding arbitrary top margins to compensate for incorrect header positioning.
- Using empty views as unexplained spacing elements.
- Allowing fixed bottom elements to overlap scrollable content.

## 1.10 Component-Level Spacing

Reusable components should own their internal spacing.

Examples:
- Cards should define consistent internal content insets.
- Buttons should maintain intentional horizontal and vertical padding.
- Inputs should provide sufficient internal breathing room.
- List items should maintain predictable content alignment.
- Badges should have balanced padding around their labels.
- Icon-label combinations should maintain consistent separation.

Avoid:
- Requiring every parent to manually correct a component's internal spacing.
- Creating different padding values for visually identical component variants without justification.
- Adding unnecessary wrappers just to introduce spacing.

## 1.11 Spacing in Modals and Bottom Sheets

Modals and bottom sheets require dedicated attention because they introduce constrained viewports and additional layout relationships.

### Modals

- Establish consistent internal content insets.
- Maintain balanced spacing between title, description, body, and actions.
- Account for screen edges and safe areas.
- Ensure content can scroll when it exceeds the available height.
- Avoid excessive empty space in short-content modals.
- Keep action areas visually distinct without unnecessarily separating them from their context.

### Bottom Sheets

- Account for top corner radius and drag-handle clearance.
- Maintain appropriate spacing between the handle, heading, and body.
- Ensure content padding does not conflict with the sheet's outer insets.
- Consider fixed-height, content-driven, and snap-point-based layouts.
- Preserve bottom safe-area clearance.
- Account for keyboard appearance and content resizing.
- Prevent scrollable content from colliding with fixed action areas.

Do not apply one universal spacing template to every modal or bottom sheet. Their dimensions and content determine the appropriate composition.

## 1.12 Common Spacing Anti-patterns

Avoid the following:

- Arbitrary margins added until an element looks aligned.
- Excessive nested padding.
- Multiple competing spacing scales.
- Unnecessary spacer views.
- Negative margins used to conceal structural problems.
- Fixed-height containers that clip dynamic content.
- Inconsistent spacing between repeated elements.
- Excessive whitespace without a compositional purpose.
- Applying identical spacing to unrelated content relationships.
- Repeatedly overriding shared component spacing at the screen level.
- Using large empty margins to compensate for incorrect Flexbox alignment.
- Introducing new design tokens for isolated exceptions.

## 1.13 Validation Checklist

Before considering spacing refinements complete, verify:

- [ ] Existing spacing conventions are preserved.
- [ ] Related elements have consistent spacing.
- [ ] Distinct content groups have clear separation.
- [ ] Parent and child spacing responsibilities are clear.
- [ ] No unnecessary cumulative padding exists.
- [ ] Horizontal alignment is intentional.
- [ ] Vertical rhythm feels balanced.
- [ ] Dynamic content does not overflow.
- [ ] Fixed elements do not obscure scrollable content.
- [ ] Modal and bottom-sheet layouts remain usable.
- [ ] Spacing adapts to relevant screen dimensions.
- [ ] No unnecessary layout wrappers or spacer elements were introduced.

**Core Principle:** Spacing is a tool for communicating relationships, hierarchy, and visual intent. It should never be treated as a collection of arbitrary numbers.
