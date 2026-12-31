
# Safe Areas & System UI

## Purpose

This reference guides the refinement of application layouts around device system interfaces and safe display regions in React Native applications.

The goal is to ensure that application content, interactive elements, and visual compositions coexist correctly with operating-system UI.

This reference applies to:
- iOS safe areas.
- Android system bars.
- Status bars.
- Navigation bars.
- Home indicators.
- Display cutouts and notches.
- Edge-to-edge layouts.
- Keyboard insets.
- Modal and bottom-sheet boundaries.
- Scrollable content near system UI.

---

## 1. Understand Safe Areas

Safe areas represent regions where application content can be displayed without being obscured by device hardware or system interfaces.

Consider:
- Status bar regions.
- Display cutouts.
- Dynamic Island.
- Home indicator areas.
- System navigation regions.
- Device-specific screen insets.

Rules:
- Inspect how the application currently handles safe areas.
- Identify whether the navigation system already manages insets.
- Avoid introducing duplicate safe-area handling.
- Preserve intentional edge-to-edge compositions.
- Do not assume identical safe-area dimensions across devices.

## 2. iOS Safe Area Handling

iOS devices have varying display characteristics, including notches, Dynamic Island, and home indicators.

When using `react-native-safe-area-context`:

- Understand the existing `SafeAreaProvider` setup.
- Use `SafeAreaView` or `useSafeAreaInsets` according to the layout requirements.
- Apply insets only where necessary.
- Avoid manually hardcoding status bar or home indicator spacing.
- Consider how safe areas interact with navigation headers and tab bars.

Example:

```tsx
import { useSafeAreaInsets } from 'react-native-safe-area-context';

function Screen() {
  const insets = useSafeAreaInsets();

  return null;
}
```

Use individual insets when specific edges require custom handling.

Do not apply every inset to every component automatically.

## 3. Android System UI

Android devices have different status bar, navigation bar, and edge-to-edge behaviours.

Consider:
- Status bar height.
- Navigation bar insets.
- Gesture navigation.
- Three-button navigation.
- Display cutouts.
- Edge-to-edge rendering.
- Android version differences.

Rules:
- Inspect the application's Android edge-to-edge configuration.
- Understand whether system bar insets are already handled by the navigation or screen container.
- Avoid assuming that status bar dimensions are fixed.
- Ensure important interactive content is not obscured by system navigation.
- Preserve intended backgrounds behind transparent system bars.
- Test gesture navigation and button navigation where supported.

Do not introduce manual status bar offsets as a universal Android solution.

## 4. Edge-to-Edge Layouts

Edge-to-edge layouts allow application backgrounds and visual content to extend behind system interface regions.

Common examples:
- Full-screen backgrounds.
- Image-heavy screens.
- Media experiences.
- Transparent headers.
- Immersive onboarding screens.

Rules:
- Distinguish background coverage from interactive content placement.
- Allow backgrounds to extend behind system bars when intended.
- Keep important text and interactive elements within appropriate safe regions.
- Ensure system icons remain readable against the background.
- Avoid unnecessary empty padding when the background is already edge-to-edge.
- Preserve intended system bar appearance.

A background can extend into unsafe regions without placing important content there.

## 5. Status Bar Composition

The status bar should integrate with the screen's visual composition.

Consider:
- Light and dark status bar content.
- Transparent status bars.
- Background contrast.
- Screen transitions.
- Modal presentation.
- Scrollable headers.

Rules:
- Maintain sufficient contrast for system icons and text.
- Avoid content overlapping the status bar.
- Preserve consistent behaviour across screen transitions.
- Avoid independently configuring status bar appearance in many unrelated components.
- Respect the existing navigation and status bar configuration.

Do not assume that a transparent status bar automatically handles content insets.

## 6. Home Indicator and Bottom Insets

The iOS home indicator occupies a region that must be considered when positioning bottom content.

Consider:
- Bottom navigation.
- Fixed action buttons.
- Bottom sheets.
- Full-screen modals.
- Scrollable content.
- Gesture-sensitive controls.

Rules:
- Prevent important controls from colliding with the home indicator.
- Account for bottom safe-area insets when necessary.
- Avoid adding the same bottom inset at multiple nested levels.
- Preserve intentional edge-to-edge backgrounds.
- Ensure scrollable content can reach its intended final position.

Do not blindly add large bottom padding to every screen.

## 7. Navigation Bar and Android Bottom Insets

Android navigation regions vary depending on system configuration.

Consider:
- Gesture navigation.
- Three-button navigation.
- Transparent navigation bars.
- Edge-to-edge content.
- Bottom navigation components.
- Floating action buttons.

Rules:
- Account for the effective bottom inset.
- Prevent interactive content from being obscured.
- Avoid fixed navigation bar offsets.
- Ensure backgrounds extend appropriately where edge-to-edge presentation is intended.
- Validate bottom actions under different navigation configurations.

## 8. Safe Areas in Scrollable Layouts

Scrollable content needs special attention around screen boundaries.

Consider:
- ScrollView.
- FlatList.
- SectionList.
- Content containers.
- Sticky headers.
- Fixed bottom actions.

Rules:
- Ensure the first important content is not hidden behind system UI.
- Ensure the final content can be reached without obstruction.
- Avoid applying safe-area padding both to the screen and scroll content unnecessarily.
- Preserve appropriate content insets.
- Consider fixed headers and tab bars when calculating available space.

A scrollable screen should remain usable from its first item to its final action.

## 9. Safe Areas in Modals and Bottom Sheets

Modal presentations can have different inset requirements from ordinary screens.

Consider:
- Full-screen modals.
- Centered dialogs.
- Bottom sheets.
- Transparent overlays.
- Keyboard-visible states.
- Nested navigation inside modals.

Rules:
- Inspect whether the modal presentation already handles safe areas.
- Prevent duplicated top and bottom insets.
- Keep actions accessible above the home indicator and navigation region.
- Account for sheet content extending to the bottom edge.
- Preserve intended backgrounds and rounded corners.
- Ensure keyboard appearance does not create excessive bottom spacing.

Do not assume that a modal inherits safe-area behaviour from its presenting screen.

## 10. Keyboard and System Insets

The keyboard changes the available visible area and may interact with system insets.

Consider:
- `KeyboardAvoidingView`.
- Keyboard visibility.
- Input focus.
- Bottom action bars.
- Scrollable forms.
- Platform-specific resize behaviour.

Rules:
- Prevent focused inputs from being obscured.
- Ensure submit actions remain accessible.
- Avoid applying keyboard compensation multiple times.
- Inspect existing navigation and keyboard handling.
- Account for safe-area and keyboard inset interactions.
- Validate both iOS and Android behaviour.

Do not apply arbitrary keyboard offsets without understanding the actual layout hierarchy.

## 11. Avoid Duplicate Inset Handling

Nested safe-area handling is a common source of layout problems.

Inspect:
- Navigation containers.
- Screen wrappers.
- Tab navigators.
- Modal providers.
- Bottom-sheet providers.
- Shared layout components.

Avoid:
- Adding safe-area padding to a screen that already receives it from its parent.
- Applying the same inset to both a container and its children.
- Hardcoding status bar heights.
- Combining automatic and manual inset handling without justification.
- Adding extra bottom padding to compensate for an incorrectly configured navigation container.

Each inset should have a clear owner.

## 12. Common Safe-Area Anti-patterns

Avoid:

- Hardcoded status bar heights.
- Hardcoded home indicator spacing.
- Duplicate safe-area padding.
- Treating all Android navigation configurations identically.
- Assuming transparent system bars handle content positioning.
- Applying every inset to every screen.
- Ignoring bottom insets for fixed actions.
- Allowing content to overlap display cutouts.
- Applying arbitrary keyboard offsets.
- Reimplementing safe-area handling when an existing navigation system already provides it.

## 13. Validation Checklist

Before considering safe-area refinements complete:

- [ ] Top content respects the intended safe region.
- [ ] Bottom actions remain accessible.
- [ ] Status bar content has sufficient contrast.
- [ ] Edge-to-edge backgrounds behave intentionally.
- [ ] No duplicate safe-area padding exists.
- [ ] Navigation bars do not obscure important content.
- [ ] Home indicator clearance is appropriate.
- [ ] Scrollable content remains accessible at both ends.
- [ ] Modals and bottom sheets handle insets correctly.
- [ ] Keyboard interactions do not introduce unwanted gaps.
- [ ] iOS and Android behaviour has been considered.
- [ ] Existing navigation inset handling is preserved.

---

## Core Principle

Safe areas should protect important content without unnecessarily restricting the visual composition.

Backgrounds may extend behind system UI. Interactive content must remain accessible. Every inset should have an intentional owner.
