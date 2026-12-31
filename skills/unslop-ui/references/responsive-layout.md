
# Responsive Layouts

## Purpose

This reference guides the refinement of responsive and adaptive layouts in existing React Native applications.

The goal is to ensure interfaces remain visually balanced, usable, and structurally consistent across different screen dimensions, aspect ratios, orientations, and available window sizes.

Responsive refinement should preserve the application's visual identity while adapting its composition to the available space.

This reference applies to:
- Different phone screen dimensions.
- Compact and large devices.
- Tablets and larger displays.
- Portrait and landscape orientations.
- Split-screen and resizable windows.
- Dynamic content and text scaling.
- Adaptive grids and multi-column layouts.
- Responsive typography and spacing.
- Platform-specific layout behaviour.

---

## 1. Understand the Available Space

Before making responsive changes, inspect the actual available window dimensions.

- Use `useWindowDimensions` when layout decisions depend on the available window size.
- Distinguish window dimensions from physical device dimensions.
- Account for system bars, safe areas, and available content space.
- Do not assume every device uses the same usable viewport.
- Consider split-screen and resizable environments where applicable.

Example:

```tsx
import { useWindowDimensions } from 'react-native';

function ResponsiveScreen() {
  const { width, height, fontScale } = useWindowDimensions();

  return null;
}
```

The values should inform meaningful layout decisions rather than trigger unnecessary device-specific styling.

## 2. Prefer Adaptive Layouts Over Device-Specific Layouts

- Build layouts that respond naturally to available space.
- Prefer Flexbox and content-driven dimensions.
- Avoid hardcoding dimensions for specific device models.
- Avoid maintaining separate layouts for every screen size.
- Introduce alternate compositions only when the available space requires them.
- Preserve component hierarchy wherever possible.

A responsive layout should adapt to the available space, not depend on identifying a particular phone model.

## 3. Breakpoints and Layout Thresholds

Breakpoints should represent meaningful changes in composition.

Examples:
- A single-column layout becoming a two-column layout.
- A compact navigation pattern becoming a wider navigation arrangement.
- A full-width card becoming a constrained-width card.
- A vertically stacked composition becoming a horizontal composition.

Rules:
- Do not introduce arbitrary breakpoints without a clear layout requirement.
- Base breakpoints on available width rather than device names.
- Reuse existing breakpoint conventions if the project already has them.
- Avoid excessive breakpoint conditions.
- Ensure the layout remains usable immediately above and below each breakpoint.
- Consider whether a component can adapt naturally without a breakpoint.

Example:

```tsx
const isWide = width >= 600;
```

The threshold above is illustrative, not a universal React Native breakpoint.

Do not assume that 600 points is appropriate for every application or component.

## 4. Compact Screen Adaptation

Compact screens require careful prioritization of content.

Consider:
- Limited horizontal space.
- Long titles and descriptions.
- Navigation actions.
- Card widths.
- Input fields.
- Button groups.
- Dense information layouts.

Rules:
- Preserve readable text sizes.
- Allow content to wrap where appropriate.
- Avoid forcing multiple actions into cramped horizontal rows.
- Reduce unnecessary decorative spacing before compromising usability.
- Allow secondary content to stack when necessary.
- Avoid clipping or truncating important information.
- Ensure touch targets remain usable.

Do not simply scale down the entire interface to fit a smaller screen.

## 5. Large Screen and Tablet Adaptation

Larger screens should not automatically produce oversized components.

Consider:
- Maximum content widths.
- Multi-column compositions.
- Side-by-side content sections.
- Wider navigation arrangements.
- Grid layouts.
- Reading widths.
- Empty space distribution.

Rules:
- Constrain text-heavy content to comfortable reading widths.
- Use additional horizontal space intentionally.
- Introduce multi-column layouts when they improve information organization.
- Avoid stretching cards and forms across the entire available width without justification.
- Maintain consistent alignment between sections.
- Preserve appropriate spacing and visual hierarchy.

A larger viewport should improve composition rather than simply enlarge every element.

## 6. Orientation Changes

Layouts should remain functional when the available window changes orientation.

Consider:
- Portrait and landscape dimensions.
- Reduced vertical space.
- Navigation and header composition.
- Keyboard visibility.
- Scrollable content.
- Modal and bottom-sheet dimensions.
- Media aspect ratios.

Rules:
- Avoid fixed heights that become restrictive in landscape.
- Ensure important actions remain accessible.
- Allow content to scroll when available vertical space decreases.
- Avoid assuming that orientation changes require a complete redesign.
- Re-evaluate compositions that depend heavily on vertical positioning.

Do not lock orientation simply to conceal layout problems unless the product genuinely requires it.

## 7. Responsive Width and Content Constraints

Use dimensions and constraints according to the intended composition.

Consider:
- `width`
- `maxWidth`
- `minWidth`
- `flex`
- `flexGrow`
- `flexShrink`
- `alignSelf`
- `aspectRatio`

Rules:
- Prefer flexible widths for content that should occupy available space.
- Use `maxWidth` to prevent content from becoming excessively wide.
- Use `minWidth` only when a minimum dimension is necessary.
- Avoid unnecessary percentage-based widths.
- Avoid hardcoded screen-width calculations when Flexbox can express the relationship.
- Keep media proportions intentional.

Example:

```tsx
<View style={{ width: '100%', maxWidth: 560, alignSelf: 'center' }}>
  {/* Content */}
</View>
```

The maximum width should reflect the application's design requirements rather than being copied indiscriminately.

## 8. Responsive Grids and Collections

Grids should adapt to available space without producing awkward item dimensions.

Consider:
- Number of columns.
- Minimum useful item width.
- Column spacing.
- Row spacing.
- Image aspect ratios.
- Uneven final rows.
- Dynamic content lengths.

Rules:
- Choose column counts based on usable width and intended item dimensions.
- Maintain consistent spacing between grid items.
- Preserve appropriate aspect ratios.
- Avoid excessively narrow cards.
- Avoid oversized cards on large displays.
- Ensure the final row remains visually intentional.

Do not increase the number of columns simply because more space is available.

## 9. Responsive Headers and Navigation

Headers and navigation elements often break first on compact screens.

Consider:
- Long titles.
- Multiple action buttons.
- Search fields.
- Back navigation.
- Tab labels.
- Profile actions.
- Navigation drawers and sidebars.

Rules:
- Preserve consistent alignment.
- Allow flexible title regions.
- Prevent action controls from overlapping.
- Consider stacking or collapsing secondary actions.
- Use horizontal scrolling only when it provides a reasonable interaction.
- Preserve touch target dimensions.
- Respect platform navigation conventions.

Avoid using arbitrary offsets to keep header elements visually centered.

## 10. Responsive Typography

Typography must adapt to available space without losing its hierarchy.

Consider:
- Text wrapping.
- Font scaling.
- Long titles.
- Multilingual content.
- Different font metrics.
- Accessibility settings.

Rules:
- Preserve the existing typography system.
- Avoid reducing font sizes simply to prevent wrapping.
- Allow descriptions and headings to occupy additional lines when necessary.
- Use truncation only when it is intentional.
- Test layouts with increased accessibility font sizes.
- Avoid fixed-height text containers that clip content.

For detailed typography decisions, consult the typography reference.

## 11. Responsive Spacing

Spacing should adapt to the composition without becoming arbitrary.

Rules:
- Preserve established spacing tokens.
- Reduce unnecessary whitespace when compact layouts require it.
- Use larger content separation where wider layouts benefit from it.
- Avoid proportionally scaling every spacing value with screen width.
- Maintain consistent internal component spacing.
- Avoid introducing device-specific margins without justification.

Responsive spacing should preserve visual rhythm across different viewport sizes.

## 12. Dynamic Content and Localization

Responsive layouts must account for content that changes independently of device dimensions.

Consider:
- Longer user names.
- Dynamic descriptions.
- Different language lengths.
- Large numbers.
- Variable list content.
- User-generated text.
- Accessibility font scaling.

Rules:
- Avoid assuming text will always have a fixed length.
- Allow components to grow when content requires it.
- Prevent neighbouring elements from overlapping.
- Validate layouts with unusually long content.
- Avoid fixed heights that depend on a specific number of text lines.
- Consider right-to-left layouts when the application supports them.

## 13. Responsive Forms and Inputs

Forms should remain usable across different viewport dimensions.

Consider:
- Input widths.
- Labels and helper text.
- Validation messages.
- Multi-column form arrangements.
- Keyboard visibility.
- Submit actions.

Rules:
- Prefer full-width inputs on compact screens.
- Use multi-column arrangements only when they improve usability.
- Preserve readable label and helper-text widths.
- Ensure validation messages do not break surrounding layouts.
- Prevent submit actions from becoming inaccessible.
- Reconsider multi-column forms when available width becomes insufficient.

## 14. Responsive Modals and Bottom Sheets

Overlays must adapt to the available viewport rather than assume a single screen size.

Consider:
- Maximum modal width.
- Available vertical height.
- Content-driven sizing.
- Scrollable bodies.
- Keyboard visibility.
- Safe-area insets.
- Action placement.

Rules:
- Avoid oversized modals on compact screens.
- Constrain modal widths on larger displays.
- Allow long content to scroll.
- Avoid fixed heights that clip dynamic content.
- Ensure bottom-sheet content remains accessible in landscape.
- Preserve action visibility when the keyboard appears.
- Re-evaluate snap points when available dimensions change.

A modal that works on a large phone may need a different presentation on a tablet.

## 15. Avoid Overengineering Responsive Behaviour

Responsive design does not require conditional logic for every dimension.

Avoid:
- Excessive breakpoint conditions.
- Device-model detection for basic layout decisions.
- Hardcoded width calculations throughout the component tree.
- Multiple nearly identical screen implementations.
- Unnecessary orientation listeners.
- Scaling every component proportionally.
- Separate styling rules for devices that can share the same composition.

Prefer the simplest adaptive layout that satisfies the actual design requirements.

## 16. Validation and Testing

Validate responsive behaviour using representative viewport configurations.

Test:
- [ ] Compact phone dimensions.
- [ ] Standard phone dimensions.
- [ ] Large phone dimensions.
- [ ] Tablet or wider viewport where supported.
- [ ] Portrait orientation.
- [ ] Landscape orientation where supported.
- [ ] Increased accessibility font scaling.
- [ ] Long text and localized content.
- [ ] Dynamic content lengths.
- [ ] Keyboard-visible states.
- [ ] Modal and bottom-sheet behaviour.
- [ ] Scrollability and overflow.
- [ ] Touch target accessibility.

Do not consider a layout responsive simply because it renders without crashing.

Check whether its visual hierarchy, proportions, readability, and interaction quality remain intentional.

---

## Core Principle

Responsive design is not about making everything smaller or larger.

It is about adapting the composition to the available space while preserving usability, visual hierarchy, and the application's design identity.
