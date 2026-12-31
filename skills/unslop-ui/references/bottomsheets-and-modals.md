# Modals & Bottom Sheets

Modals and bottom sheets temporarily place an interaction above the current screen.

They should help users complete a focused task without losing context. They should not become a dumping ground for content that does not fit the underlying screen.

A good modal has a clear purpose, an intentional presentation, predictable dismissal behavior, and a layout that adapts to content, safe areas, keyboards, and gestures.

The agent must understand the difference between:
- A full-screen modal.
- A centered dialog.
- A native page or form sheet.
- A bottom sheet.
- A bottom sheet with multiple snap points.
- A modal containing scrollable content.
- A persistent sheet that is part of the screen rather than a temporary modal.

Do not assume every overlay should slide up from the bottom.

---

## 01. Choose the Right Presentation

Start by understanding the task.

Ask:
- Does the user need to make a quick decision?
- Is this a short confirmation or a multi-step interaction?
- Does the user need to see the underlying screen?
- Is the interaction related to a specific item?
- How much content is required?
- Does the interaction need a keyboard?
- Is the user expected to scroll?
- Does the interaction require a dedicated navigation flow?

### Dialog

Use a dialog for:
- Destructive-action confirmation.
- Short warnings.
- Permission explanations.
- Small, focused decisions.
- Brief information requiring acknowledgement.

A dialog should not contain a long form or a large collection of unrelated actions.

### Bottom sheet

Use a bottom sheet for:
- Contextual actions.
- Filters and sorting.
- Quick selections.
- Compact forms.
- Media controls.
- Additional information about a selected item.
- Short workflows where the original screen remains relevant.

### Full-screen modal

Use a full-screen modal when:
- The task needs substantial space.
- The content is complex.
- There are several form fields.
- The interaction resembles a separate workflow.
- The keyboard and content need a larger working area.
- The user needs to focus on a task independent of the previous screen.

### Native page or form sheet

On iOS, native sheet presentations can provide a platform-consistent experience, particularly on larger devices.

Consider native presentation when the application already follows platform conventions and the task benefits from them.

### Decision rule

| Interaction | Preferred presentation |
|---|---|
| Confirm deletion | Dialog |
| Choose a quick action | Bottom sheet |
| Filter a collection | Bottom sheet |
| Select a compact option | Bottom sheet or popover |
| Edit several fields | Full-screen modal or dedicated screen |
| Complete a complex workflow | Dedicated screen |
| Show contextual item details | Bottom sheet |
| Display a short warning | Dialog |

These are starting points, not absolute rules. Follow the application's established interaction language.

---

## 02. Understand the Existing Modal System

Before creating or modifying a modal, inspect the application.

Look for:
- Existing modal components.
- Existing bottom sheet libraries.
- Shared overlay or portal providers.
- Gesture Handler setup.
- Reanimated configuration.
- Existing backdrop components.
- Safe-area handling.
- Keyboard management.
- Navigation presentation conventions.
- Existing animation and dismissal behavior.

Reuse the established implementation when it is reliable.

Do not introduce another modal library just to implement a small visual variation.

Do not mix multiple overlay systems without understanding how they interact.

### Library awareness

Common implementations include:

- React Native's built-in `Modal`.
- `@gorhom/bottom-sheet`.
- Expo UI's platform-native bottom sheet components.
- Existing navigation or design-system modal primitives.

The correct choice depends on the project's dependencies, Expo SDK compatibility, platform requirements, and existing architecture.

Do not assume that a library used by another project is automatically the right choice here.

---

## 03. React Native Modal

React Native provides a built-in `Modal` component.

It presents content above the enclosing view.

```tsx
import { Modal, View, Text } from 'react-native';

<Modal
  visible={visible}
  animationType="fade"
  transparent
  onRequestClose={handleClose}
>
  <View style={styles.overlay}>
    <View style={styles.dialog}>
      <Text>Are you sure?</Text>
    </View>
  </View>
</Modal>
```

Important properties include:

- `visible`: controls presentation.
- `animationType`: `none`, `slide`, or `fade`.
- `transparent`: allows content to appear over a transparent modal background.
- `onRequestClose`: handles platform dismissal requests.
- `onShow`: called after presentation.
- `onDismiss`: called after dismissal on iOS.
- `presentationStyle`: controls iOS modal presentation.
- `statusBarTranslucent`: controls whether the modal extends under the Android status bar.
- `navigationBarTranslucent`: controls whether the modal extends under the Android navigation bar.

### Android back behavior

Implement `onRequestClose`.

When a React Native `Modal` is open, Android hardware back-button handling is routed through this callback. Normal `BackHandler` events are not emitted while the modal is open.

Do not assume the navigation stack will automatically close the modal.

### iOS dismissal behavior

Understand the selected presentation style.

`presentationStyle` supports:
- `fullScreen`
- `pageSheet`
- `formSheet`
- `overFullScreen`

`allowSwipeDismissal` can enable swipe-to-dismiss behavior on iOS. It requires `onRequestClose` to handle dismissal.

Do not enable swipe dismissal automatically when the modal contains an unfinished task or unsaved changes.

### Transparent modals

When `transparent` is enabled:
- Draw the backdrop intentionally.
- Prevent unintended interaction with the underlying screen.
- Check the system-bar appearance.
- Handle the overlay's safe areas.
- Avoid assuming the default modal background will provide the desired appearance.

Remember that on iOS, `transparent` changes the presentation behavior and causes `presentationStyle` to be ignored.

---

## 04. Bottom Sheet Anatomy

A bottom sheet usually consists of:

1. Sheet surface.
2. Handle or drag indicator.
3. Header.
4. Optional description.
5. Main content.
6. Scrollable region, if needed.
7. Optional footer or primary action.
8. Backdrop.

Not every sheet needs every element.

### Handle

A handle communicates that the surface can be dragged.

Use:
- A subtle, appropriately sized indicator.
- Sufficient visual separation from the content.
- A predictable drag interaction.

Do not make the handle visually dominant.

If dragging is disabled, do not show a handle that implies the sheet can be dragged.

### Header

A header should establish the sheet's purpose.

It may contain:
- A title.
- A short description.
- A close button.
- A contextual action.

Avoid adding a large navigation header to a sheet intended for one quick decision.

### Footer

A footer may contain:
- Primary action.
- Secondary action.
- Cancel or dismiss action.
- Contextual status.

If the footer remains fixed while content scrolls, it must not cover the last content item.

---

## 05. Snap Points and Sheet Heights

Snap points define the positions at which a sheet can settle.

Typical examples:
- Compact: enough space for a small action list.
- Intermediate: enough space for a short form or selection.
- Expanded: enough space for detailed content.

Example using `@gorhom/bottom-sheet`:

```tsx
const snapPoints = useMemo(
  () => ['25%', '55%', '90%'],
  []
);

<BottomSheet
  index={0}
  snapPoints={snapPoints}
  enablePanDownToClose
>
  <BottomSheetView>
    <SheetContent />
  </BottomSheetView>
</BottomSheet>
```

Snap points should reflect meaningful interaction states.

Do not add three snap points simply because the API allows them.

### Choosing snap points

Consider:
- Available screen height.
- Header and footer height.
- Content length.
- Keyboard appearance.
- Safe-area insets.
- Device orientation.
- Whether the user needs to see the underlying screen.
- Whether the expanded sheet should leave space for system UI.

Avoid choosing percentages based only on a screenshot from one device.

### Dynamic sizing

Dynamic sizing allows a sheet to adapt to the measured content height.

It is useful for:
- Short action lists.
- Variable-length descriptions.
- Selection menus.
- Content that changes based on user input.

In `@gorhom/bottom-sheet` v5, dynamic sizing can calculate the content height and incorporate it into the sheet's snap points.

Important:
- Use the library's provided scrollable components where required.
- Set an appropriate maximum content size when the sheet must not exceed a certain height.
- Test both short and long content.
- Check how changing content affects the sheet's height.

A critical detail: dynamic sizing can insert an additional snap point into the provided snap-point array and sort the final values. This can change snap-point indices.

Do not assume that an index always represents the same physical height when dynamic sizing is enabled.

Use fixed snap points when the interaction requires predictable, explicitly controlled positions.

Do not force dynamic sizing when it makes the sheet's behavior less predictable.

---

## 06. Content Layout Inside a Sheet

Sheet content should be designed around the available space.

A common hierarchy:

```tsx
<BottomSheet>
  <BottomSheetView style={styles.container}>
    <SheetHeader />

    <View style={styles.content}>
      <SheetBody />
    </View>

    <SheetFooter />
  </BottomSheetView>
</BottomSheet>
```

Consider:
- Header height.
- Content padding.
- Footer height.
- Vertical spacing.
- Maximum content height.
- Scroll behavior.
- Safe-area padding.

Do not use arbitrary fixed heights to make the sheet look correct on one device.

### Short content

Short content should not leave an awkward, excessively tall sheet.

Use content-driven sizing or a deliberate compact snap point.

### Long content

Long content should scroll inside the sheet.

Do not make a sheet grow beyond the usable screen height just to fit every child.

The sheet surface should remain within a reasonable viewport, with content scrolling when necessary.

### Variable content

Account for:
- Long titles.
- Multiline descriptions.
- Different option counts.
- Validation messages.
- Localization.
- Accessibility font scaling.
- Images and attachments.

Do not assume the content height will remain constant.

---

## 07. Scrolling Inside Bottom Sheets

A sheet containing long content needs a clear scroll and gesture model.

With `@gorhom/bottom-sheet`, use its integrated scrollable components where appropriate:

- `BottomSheetScrollView`
- `BottomSheetFlatList`
- `BottomSheetSectionList`
- `BottomSheetVirtualizedList`

These components are designed to coordinate scrolling with sheet gestures.

Example:

```tsx
<BottomSheet>
  <BottomSheetScrollView
    contentContainerStyle={styles.content}
  >
    <LongSheetContent />
  </BottomSheetScrollView>
</BottomSheet>
```

For large collections, prefer the integrated virtualized list components instead of rendering every item inside a regular scroll view.

### Sheet gesture versus content scroll

Understand the expected interaction:

- When content is at the top, dragging downward may collapse the sheet.
- When content is scrolled down, dragging should normally scroll the content.
- Dragging the handle should control the sheet.
- Scrolling should not unexpectedly dismiss the sheet.

The exact behavior depends on the library's configuration.

Do not create competing vertical gesture handlers without a clear reason.

### Fixed footer with scrollable content

A common composition is:

```tsx
<BottomSheet>
  <View style={styles.sheet}>
    <SheetHeader />

    <BottomSheetScrollView
      contentContainerStyle={styles.scrollContent}
    >
      <SheetBody />
    </BottomSheetScrollView>

    <SheetFooter />
  </View>
</BottomSheet>
```

The footer should remain visible while the content scrolls.

Ensure:
- The scroll region has a bounded available height.
- The footer does not cover content.
- The final content item can scroll above the footer.
- The footer accounts for bottom safe-area space.
- The layout still works with the keyboard visible.

Do not put the footer inside the scroll view if it is meant to stay fixed.

---

## 08. Backdrop and Dismissal

The backdrop separates the active sheet from the underlying screen.

It should:
- Establish focus on the sheet.
- Reduce visual distraction.
- Communicate that the underlying content is temporarily inactive.
- Provide a deliberate dismissal interaction where appropriate.

### Backdrop interaction

Decide whether tapping outside should:
- Dismiss the sheet.
- Collapse it.
- Do nothing.

This decision depends on the task.

For a quick action sheet, backdrop dismissal is usually reasonable.

For a form with unsaved changes, dismissal may require confirmation.

Do not make backdrop dismissal destructive.

### Dismissal methods

Consider:
- Close button.
- Backdrop tap.
- Dragging down.
- Android hardware back.
- Successful completion.
- Navigation changes.

These should not conflict.

### Unsaved changes

If the user has entered data:
- Preserve the input if reopening is expected.
- Warn before discarding important unsaved work.
- Do not silently lose data.
- Make the dismissal behavior consistent across all exit paths.

### Dismissal state

Ensure the modal's visibility state and its actual presentation remain synchronized.

Avoid:
- Double dismissal.
- Reopening during an exit animation.
- Triggering callbacks multiple times.
- Leaving invisible overlays mounted and intercepting touches.
- Resetting data before the dismissal animation completes when the content still needs it.

---

## 09. Keyboard Handling

Keyboard behavior is one of the most common sources of broken bottom sheets.

Inspect:
- Does the sheet move when the keyboard opens?
- Does it resize?
- Does the content scroll?
- Is the focused input visible?
- Is the footer still accessible?
- Does the keyboard cover the primary action?
- Does dismissing the keyboard restore the expected position?

### Gorhom keyboard support

`@gorhom/bottom-sheet` provides integrated keyboard handling.

Relevant configuration includes:
- `keyboardBehavior`
- `keyboardBlurBehavior`
- `enableBlurKeyboardOnGesture`
- `android_keyboardInputMode`

It also provides `BottomSheetTextInput`, which integrates with the library's keyboard handling.

Example:

```tsx
import {
  BottomSheet,
  BottomSheetTextInput,
  BottomSheetView,
} from '@gorhom/bottom-sheet';

<BottomSheet
  snapPoints={['50%', '90%']}
  keyboardBehavior="interactive"
  keyboardBlurBehavior="restore"
>
  <BottomSheetView>
    <BottomSheetTextInput
      placeholder="Enter your message"
    />
  </BottomSheetView>
</BottomSheet>
```

Use the correct options for the actual interaction and installed library version.

### Custom TextInput

If using a custom input component, inspect the bottom sheet library's integration requirements.

Do not assume a standard `TextInput` will automatically participate in every library's keyboard coordination.

### Keyboard and footer

For forms with a fixed footer:
- Keep the primary action visible when possible.
- Avoid overlapping the input and footer.
- Ensure the final input can scroll into view.
- Test both platforms.
- Test different keyboard heights.

Do not automatically combine multiple keyboard-avoidance systems. Two competing mechanisms can cause excessive movement or incorrect offsets.

---

## 10. Safe Areas and System UI

Use the safe-area strategy established in `safe-areas.md`.

Check:
- Top sheet content does not overlap the status bar.
- Expanded sheets respect the top inset where required.
- Bottom content does not overlap the home indicator.
- Fixed footers account for bottom insets.
- System navigation bars remain legible.
- Insets are not applied twice.

### Top edge

An expanded sheet may extend toward the top of the screen.

Decide whether:
- The sheet surface extends behind the status bar.
- The content begins below the top safe area.
- The handle remains within the visible area.
- A close action remains accessible.

### Bottom edge

A sheet that reaches the bottom of the screen must account for:
- iOS home indicator.
- Android gesture navigation.
- Android three-button navigation.
- Keyboard visibility.

Do not hardcode the same bottom padding for every device.

The surface and the content do not necessarily need identical inset behavior.

---

## 11. Animation and Motion

Animation should communicate the sheet's presentation and dismissal, not become the main attraction.

Consider:
- Entrance direction.
- Backdrop fade.
- Sheet movement.
- Spring behavior.
- Gesture responsiveness.
- Dismissal timing.
- Reduced motion preferences.

### Motion principles

- The sheet should respond directly to user gestures.
- The backdrop should transition naturally with the sheet.
- The animation should not feel detached from the gesture.
- Avoid excessive bounce.
- Avoid unnecessarily long transitions.
- Avoid delaying user interaction after presentation.
- Respect reduced-motion preferences.

Do not create multiple independent animations for elements that should move together.

Do not add decorative spring effects to every child when the sheet itself already has sufficient motion.

---

## 12. Modal and Sheet Stacking

Avoid presenting multiple overlays simultaneously unless the interaction explicitly requires it.

Examples of problematic behavior:
- A dialog opening above a sheet without a clear reason.
- A second sheet opening while the first remains interactive.
- A dropdown rendering behind the modal surface.
- A nested modal that cannot be dismissed independently.

If stacking is necessary:
- Define which overlay owns focus.
- Define the dismissal order.
- Keep the active overlay visually above inactive overlays.
- Prevent background interactions.
- Ensure Android back behavior is predictable.
- Test navigation and gesture behavior.

Use the existing modal provider or library's supported stacking mechanism where available.

Do not invent a custom stacking system before inspecting the existing architecture.

---

## 13. Accessibility

A modal temporarily changes the user's interaction context.

Check:
- The modal has a meaningful title or accessible label.
- Screen readers can identify the active content.
- Focus moves into the modal when appropriate.
- Focus returns to the triggering control after dismissal.
- Background content is not unintentionally reachable.
- Buttons have descriptive labels.
- The close action is accessible.
- Text scales without clipping.
- Actions do not rely only on dragging or tapping the backdrop.

On React Native, inspect accessibility properties such as:
- `accessibilityViewIsModal` on iOS.
- `accessibilityLabel`.
- `accessibilityRole`.
- `accessibilityHint`.
- `accessibilityState`.

For custom overlay implementations, verify how accessibility focus and background isolation are handled.

Do not assume that visually placing a view above another view automatically makes the background inaccessible to screen readers.

---

## 14. Responsive Behavior

A bottom sheet should adapt to the available screen dimensions.

Check:
- Compact phones.
- Larger phones.
- Tablets.
- Landscape orientation where supported.
- Different safe-area dimensions.
- Large accessibility font sizes.

A sheet that fills almost the entire screen on a small device may look like a centered dialog on a tablet.

Consider:
- Maximum width.
- Horizontal alignment.
- Maximum height.
- Content width.
- Snap points.
- Whether a native page or form sheet is more appropriate.

Do not stretch every sheet to the full tablet width.

Do not assume a percentage-based snap point produces the same usable content area on every device.

---

## 15. Forms and Validation Inside Sheets

Forms inside sheets need enough room to work comfortably.

Check:
- Input spacing.
- Labels and descriptions.
- Error messages.
- Focus order.
- Keyboard behavior.
- Scrollability.
- Submit and cancel actions.
- Loading and success states.

Validation messages can change the content height.

The sheet should handle this without clipping or jumping unpredictably.

Do not close the sheet immediately after a failed submission.

Preserve user input and communicate the error.

For complex forms, consider whether a dedicated screen is a better interaction than a cramped sheet.

---

## 16. Loading, Empty, Error, and Success States

A sheet must handle more than its initial appearance.

### Loading

- Prevent duplicate submissions.
- Show progress in the relevant area.
- Keep the interaction understandable.
- Avoid blocking dismissal without a clear reason.

### Error

- Explain what failed.
- Keep user input where possible.
- Provide a retry action.
- Avoid replacing the entire sheet with an unrelated error screen.

### Success

- Communicate completion.
- Close the sheet when appropriate.
- Preserve context when the user should continue interacting with the underlying screen.

### Empty state

If the sheet contains a selectable collection:
- Explain why there are no results.
- Provide an appropriate next action.
- Keep the sheet height intentional.
- Avoid leaving an unnecessarily large blank surface.

---

## 17. Common Anti-Patterns

Avoid:

- Using a bottom sheet for a complex workflow that needs a full screen.
- Using a dialog for a long form.
- Choosing snap points without considering content and device dimensions.
- Allowing dynamic content to exceed the usable screen height.
- Assuming dynamic snap-point indices remain unchanged.
- Placing a large list inside a non-virtualized scroll container.
- Using ordinary scroll views when library-integrated scrollables are required.
- Allowing sheet gestures and content scrolling to fight each other.
- Letting a fixed footer cover the final content item.
- Ignoring the keyboard.
- Applying safe-area insets twice.
- Allowing accidental dismissal of important unsaved work.
- Leaving invisible overlays mounted and interactive.
- Stacking multiple overlays without a dismissal strategy.
- Ignoring Android hardware back.
- Using excessive animation.
- Making the drag handle the only dismissal method.
- Assuming accessibility is handled automatically.
- Hardcoding sheet dimensions for one device.
- Introducing a second modal library without inspecting the existing system.

---

## 18. Refinement Workflow

When reviewing an existing modal or bottom sheet:

1. Identify the task and choose the correct presentation pattern.
2. Inspect the existing modal architecture and dependencies.
3. Understand the presentation and dismissal lifecycle.
4. Inspect the sheet's height and snap-point behavior.
5. Check the content hierarchy and spacing.
6. Determine whether the content needs scrolling.
7. Verify the relationship between sheet gestures and scroll gestures.
8. Inspect keyboard behavior and focused input visibility.
9. Verify safe-area and system-bar handling.
10. Check fixed headers and footers.
11. Inspect backdrop and dismissal behavior.
12. Check unsaved data handling.
13. Verify animation and reduced-motion behavior.
14. Check accessibility focus and screen-reader behavior.
15. Test compact and large screens.
16. Test iOS and Android.
17. Preserve existing working interactions.

Do not replace a working native presentation with a custom one just to make it visually different.

---

## 19. Validation Checklist

- [ ] The presentation pattern matches the task.
- [ ] The existing modal architecture is understood.
- [ ] The sheet has an intentional height.
- [ ] Snap points represent meaningful states.
- [ ] Dynamic sizing has a sensible maximum.
- [ ] Dynamic snap-point index changes are accounted for.
- [ ] Content grows without clipping.
- [ ] Long content scrolls correctly.
- [ ] Large collections use virtualization.
- [ ] Sheet and content gestures work together.
- [ ] The backdrop behaves intentionally.
- [ ] Every dismissal method works.
- [ ] Android hardware back is handled.
- [ ] Unsaved changes are not lost unexpectedly.
- [ ] The keyboard does not cover important content.
- [ ] Fixed actions remain accessible.
- [ ] Safe-area insets are handled exactly once.
- [ ] System bars remain legible.
- [ ] Animation feels natural.
- [ ] Reduced-motion preferences are respected.
- [ ] Stacked overlays behave predictably.
- [ ] Screen-reader focus is handled.
- [ ] Content scales with accessibility settings.
- [ ] Compact and large screens are tested.
- [ ] Both iOS and Android are tested.

---

## Core Principle

A modal should focus attention. A bottom sheet should preserve context.

Use the smallest presentation that comfortably supports the task. Let content determine the layout, let gestures behave predictably, and never sacrifice accessibility or interaction quality for a polished screenshot.
