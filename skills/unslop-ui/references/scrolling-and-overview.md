
# Scrolling & Overflow

Scrolling is part of layout design.

A screen should not simply become scrollable because its content does not fit. The agent must understand what content belongs in the scrollable region, what should remain fixed, how content behaves when it grows, and how scrolling interacts with touch gestures, keyboards, safe areas, and system UI.

The goal is to create scrolling experiences that feel intentional, predictable, accessible, and performant on both iOS and Android.

---

## 01. Understand the Scrollable Area

Before changing a scrolling layout, identify:

- Which region is supposed to scroll?
- Is the entire screen scrollable, or only one section?
- Are headers expected to remain visible?
- Are bottom actions fixed or part of the content?
- Can content grow beyond the initial viewport?
- Does the screen need horizontal scrolling?
- Are there nested scrolling regions?
- Does the keyboard change the available space?
- Are safe-area insets already handled by a parent?

Do not make the entire screen scrollable when only one section needs to scroll.

### Common screen compositions

**Entire screen scrolls**

Appropriate for:
- Profile screens
- Long settings pages
- Articles and detail screens
- Informational onboarding
- Forms with no permanently fixed actions

**Header stays fixed, content scrolls**

Appropriate for:
- Search screens
- Tabbed content
- Screens with persistent navigation or filters
- Dashboards with a fixed top bar

**Content scrolls, bottom action stays fixed**

Appropriate for:
- Checkout
- Multi-step forms
- Confirmation screens
- Screens with a primary action that should remain accessible

**Multiple independent scroll regions**

Appropriate only when each region has a clear purpose, such as a horizontal carousel inside a vertically scrolling feed.

The agent should choose the simplest composition that satisfies the interaction.

---

## 02. Choose the Correct Scrolling Component

React Native provides three common choices.

### ScrollView

Use `ScrollView` when:
- Content is relatively small and bounded.
- The screen contains a limited number of mixed components.
- Every child can reasonably be mounted at once.
- The content is more like a document or form than a large data collection.

Examples:
- Profile details
- Settings
- A short onboarding page
- A product detail page
- A small form

```tsx
<ScrollView
  contentContainerStyle={styles.content}
  showsVerticalScrollIndicator={false}
>
  <ProfileHeader />
  <AccountDetails />
  <Preferences />
  <SupportSection />
</ScrollView>
```

Important:
- A `ScrollView` must have bounded height.
- Its parent layout must provide a finite available height.
- Missing `flex: 1` somewhere in the parent chain is a common cause of broken scrolling.
- All children are rendered, even when they are outside the viewport.

Do not use a `ScrollView` for hundreds of repeated data items just because it is easier to write.

### FlatList

Use `FlatList` when:
- Rendering a collection of similar items.
- The collection may grow or change.
- The list contains enough items that mounting everything is wasteful.
- You need list-specific features such as separators, pagination, refresh, or multiple columns.

Examples:
- Activity feeds
- Search results
- Notifications
- Messages
- Contacts
- Product collections

```tsx
<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => <ListItem item={item} />}
  ItemSeparatorComponent={() => <View style={styles.separator} />}
/>
```

Do not choose `FlatList` simply because it sounds more performant. For a small, static collection of a few heterogeneous sections, `ScrollView` may be simpler and more appropriate.

### SectionList

Use `SectionList` when:
- Items are grouped into meaningful sections.
- Each group has its own heading.
- The data has a natural section-based structure.

Examples:
- Contacts grouped by alphabet
- Transactions grouped by date
- Settings grouped by category
- Messages grouped by day

```tsx
<SectionList
  sections={sections}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => <ListItem item={item} />}
  renderSectionHeader={({ section }) => (
    <SectionHeader title={section.title} />
  )}
/>
```

Do not manually construct a large sectioned list inside a `ScrollView` when `SectionList` already provides the required behavior.

### Decision rule

| Situation | Preferred component |
|---|---|
| Small mixed content | ScrollView |
| Large repeated collection | FlatList |
| Grouped collection | SectionList |
| Custom data structure requiring lower-level control | VirtualizedList |

---

## 03. ScrollView Layout and Content Sizing

Understand the difference between the scroll container and its content.

- `style` styles the scrollable viewport.
- `contentContainerStyle` styles the container holding the children.

This distinction matters when applying padding, alignment, spacing, or minimum height.

```tsx
<ScrollView
  style={styles.scroll}
  contentContainerStyle={styles.scrollContent}
>
  {children}
</ScrollView>
```

```tsx
const styles = StyleSheet.create({
  scroll: {
    flex: 1,
  },
  scrollContent: {
    paddingHorizontal: 20,
    paddingVertical: 24,
    gap: 20,
  },
});
```

### Short content should still look intentional

A common issue occurs when a screen has little content.

For example:
- An empty state appears stuck to the top.
- A short form does not fill the available screen.
- A footer does not sit at the bottom when content is short.

Use `flexGrow: 1` on the content container when the layout needs to occupy at least the available viewport.

```tsx
<ScrollView
  contentContainerStyle={{
    flexGrow: 1,
    padding: 24,
  }}
>
  <EmptyState />
</ScrollView>
```

`flexGrow: 1` allows the content container to fill available space while still growing when content becomes taller.

Do not use `flex: 1` indiscriminately on the content container. Understand whether the content should grow, fill, or scroll.

### Avoid fixed heights for dynamic content

Do not force content into fixed heights when:
- Text can wrap.
- Localization can increase text length.
- Accessibility font scaling is enabled.
- User-generated content is present.
- Images have varying aspect ratios.

Prefer content-driven dimensions and minimum constraints where appropriate.

---

## 04. FlatList and SectionList Behavior

Virtualized lists render a limited window of items rather than mounting every item at once.

This improves memory usage and performance, but introduces behavior the agent must understand.

### Item state is not guaranteed to persist

An item can leave the render window and be unmounted.

Do not keep important state exclusively inside a row component when it must survive scrolling.

Examples of state that should live outside the row:
- Selected items
- Expanded/collapsed state that must persist
- Draft input values
- Playback or processing state
- User interaction state

Store persistent item state in the parent, a state store, or the data model.

### Stable keys

Use stable, unique identifiers.

```tsx
<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  renderItem={renderItem}
/>
```

Avoid array indices as keys when items can be inserted, removed, reordered, or updated.

Unstable keys can cause incorrect item reuse, unexpected state changes, and rendering problems.

### External dependencies and extraData

`FlatList` and `SectionList` use shallow prop comparison.

If `renderItem` depends on external state, the list may not update when that state changes unless a changed prop is passed to the list.

```tsx
<FlatList
  data={items}
  extraData={selectedId}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <SelectableItem
      item={item}
      selected={item.id === selectedId}
    />
  )}
/>
```

Do not add `extraData` automatically. Use it when rendering actually depends on values outside the list's data.

### Keep list rows focused

A row should:
- Render only what it needs.
- Avoid expensive calculations during every render.
- Avoid unnecessary state.
- Avoid deeply nested component trees without a reason.
- Avoid loading large images unnecessarily.
- Use stable callbacks where profiling shows they help.

Do not prematurely wrap every component in `memo` or every function in `useCallback`. Optimize based on actual rendering behavior.

---

## 05. List Performance

Do not treat virtualization as a guarantee of smooth scrolling.

The list still needs efficient row rendering, sensible item sizes, and appropriate data handling.

### Optimize row composition first

Before changing list tuning props:
1. Inspect the row component.
2. Remove unnecessary work during render.
3. Avoid repeatedly transforming large data arrays inside render.
4. Use appropriately sized images.
5. Avoid expensive effects triggered by every row.
6. Check whether state updates cause every row to rerender.
7. Profile on a real device.

### getItemLayout

Use `getItemLayout` when item dimensions are known and consistent.

```tsx
const ITEM_HEIGHT = 72;
const SEPARATOR_HEIGHT = 1;

<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  getItemLayout={(_, index) => ({
    length: ITEM_HEIGHT + SEPARATOR_HEIGHT,
    offset: (ITEM_HEIGHT + SEPARATOR_HEIGHT) * index,
    index,
  })}
  renderItem={renderItem}
/>
```

Benefits:
- More accurate scroll positioning.
- More efficient `scrollToIndex` behavior.
- Less measurement work for fixed-size rows.

Do not use it when item heights vary unpredictably. Incorrect measurements can cause scrolling to land at the wrong position.

### initialNumToRender

Controls how many items render initially.

Use enough items to fill the first viewport without mounting a large unnecessary batch.

### windowSize

Controls how many viewport lengths are kept in the render window.

A larger window can reduce blank areas during fast scrolling, but increases the number of mounted items and memory usage.

A smaller window can reduce memory usage, but may expose blank areas during fast scrolling.

### maxToRenderPerBatch

Controls how many items are rendered in an incremental batch.

Larger batches can improve fill rate, but may temporarily interfere with interactions and responsiveness.

### updateCellsBatchingPeriod

Controls the delay between incremental rendering batches.

Changing it affects the balance between fill rate and responsiveness.

### Tuning principle

Do not blindly copy performance values from another app.

Tune only when there is an observed issue, and evaluate the trade-off on representative devices and data.

---

## 06. Avoid Nested Virtualized Lists

A common source of warnings and unpredictable behavior is placing a vertical `FlatList` or `SectionList` inside another vertical virtualized list.

Avoid this structure when both lists are intended to scroll independently in the same direction.

Potential problems:
- Conflicting scroll ownership.
- Broken virtualization assumptions.
- Unexpected measurement behavior.
- Performance degradation.
- Nested scrolling gestures that feel unreliable.

Prefer:
- One `SectionList` for grouped data.
- One `FlatList` with a `ListHeaderComponent`.
- A single virtualized list with heterogeneous row types.
- A horizontal list inside a vertical list when the interaction genuinely requires it.

If nested scrolling is necessary, understand the platform behavior and test the exact gesture interaction on both iOS and Android.

Do not assume `nestedScrollEnabled` is a universal fix. It is an Android-specific prop and does not replace a sound scrolling hierarchy.

---

## 07. Headers, Footers, and Separators

Use list composition props rather than wrapping the list in unnecessary containers.

Useful APIs:
- `ListHeaderComponent`
- `ListFooterComponent`
- `ItemSeparatorComponent`
- `SectionSeparatorComponent`
- `renderSectionHeader`
- `renderSectionFooter`

Example:

```tsx
<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  ListHeaderComponent={<FeedHeader />}
  ListFooterComponent={<FeedFooter />}
  ItemSeparatorComponent={ItemSeparator}
  renderItem={({ item }) => <FeedItem item={item} />}
/>
```

Use these APIs to keep the list structure clear.

Do not use separators when spacing or card backgrounds communicate the same separation more naturally.

### Sticky headers

For a `ScrollView`, `stickyHeaderIndices` can pin selected child indices to the top.

For sectioned data, `SectionList` supports sticky section headers.

Use sticky headers when they help users understand their current context or keep relevant controls accessible.

Examples:
- Alphabetical contact headings.
- Date group headings.
- Category filters.
- Persistent section navigation.

Check:
- Whether the header overlaps the navigation bar.
- Whether safe-area spacing is handled.
- Whether the sticky surface has an appropriate background.
- Whether shadows or borders appear only when useful.
- Whether the header obscures content during scrolling.

Do not make every header sticky just because the API supports it.

---

## 08. Horizontal Scrolling and Carousels

Horizontal scrolling is appropriate for:
- Category chips.
- Media cards.
- Product collections.
- Onboarding pages.
- Compact filters.
- Related content.

Example:

```tsx
<ScrollView
  horizontal
  showsHorizontalScrollIndicator={false}
  contentContainerStyle={styles.carouselContent}
>
  {items.map((item) => (
    <CarouselCard key={item.id} item={item} />
  ))}
</ScrollView>
```

For a large or dynamic horizontal collection, consider a horizontal `FlatList`.

### Design considerations

- Keep enough of the next item visible when it helps communicate horizontal scrollability.
- Use consistent card widths when the collection is uniform.
- Use intentional spacing between items.
- Avoid clipping shadows unintentionally.
- Keep touch targets accessible.
- Consider how the carousel behaves when the screen width changes.
- Avoid making horizontal scroll the only way to access essential information.

### Scroll snapping

Use `pagingEnabled`, `snapToInterval`, or `snapToOffsets` only when the interaction benefits from deliberate snapping.

Do not add snapping to ordinary horizontal collections where free scrolling feels more natural.

Test the final behavior with different item widths and device sizes.

---

## 09. Pull to Refresh

Pull-to-refresh should communicate that the content is being refreshed, not simply animate without a meaningful action.

`RefreshControl` can be used with a vertical `ScrollView`, and list components support refresh props as well.

```tsx
const [refreshing, setRefreshing] = useState(false);

const onRefresh = async () => {
  setRefreshing(true);

  try {
    await refetch();
  } finally {
    setRefreshing(false);
  }
};

<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  renderItem={renderItem}
  refreshing={refreshing}
  onRefresh={onRefresh}
/>
```

Important:
- `refreshing` is controlled.
- Set it to `true` when refresh starts.
- Reset it after the request completes, including failure cases.
- Do not allow repeated refresh requests to create overlapping operations.
- Preserve existing content while refreshing when appropriate.
- Show a proper error state if refresh fails and there is no usable content.

Consider the platform-specific appearance of the refresh indicator.

Do not implement a custom pull gesture when the native interaction already satisfies the design.

---

## 10. Pagination and Infinite Scrolling

For large server-backed collections, use pagination rather than loading everything at once.

`FlatList` and `SectionList` provide `onEndReached` and `onEndReachedThreshold`.

Example:

```tsx
<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  renderItem={renderItem}
  onEndReached={loadNextPage}
  onEndReachedThreshold={0.5}
  ListFooterComponent={
    isLoadingMore ? <LoadingIndicator /> : null
  }
/>
```

The implementation must handle:
- A request already in progress.
- Repeated end-reached callbacks.
- Empty pages.
- Duplicate items.
- Network errors.
- Reaching the final page.
- Refreshing while pagination is active.
- Changing filters or search queries.
- Resetting pagination when the data source changes.

Do not assume `onEndReached` is called exactly once for a user reaching the end.

Guard the loading operation in the data layer or component state.

Avoid triggering multiple requests for the same page.

### Footer states

The footer can represent:
- Loading more items.
- No more results.
- A retry action after pagination fails.

Do not display a loading spinner permanently after the final page.

---

## 11. Fixed Bottom Actions

A frequent layout problem is placing a primary action inside the scrollable content when it should remain accessible.

Examples:
- Continue
- Submit
- Buy now
- Save changes
- Confirm booking

A common composition is:

```tsx
<View style={styles.screen}>
  <ScrollView
    style={styles.scroll}
    contentContainerStyle={styles.content}
  >
    <ScreenContent />
  </ScrollView>

  <View style={styles.bottomAction}>
    <PrimaryButton title="Continue" onPress={handleContinue} />
  </View>
</View>
```

The screen should:
- Have a bounded viewport.
- Let the content region consume available space.
- Keep the action outside the scrollable region.
- Account for the bottom safe area.
- Prevent the button from covering the last content item.

If the bottom action overlays the scrollable area, add sufficient bottom content padding so the last item can scroll above it.

Do not solve overlap by arbitrarily adding large padding without understanding the actual footer height and safe-area inset.

### When the action should scroll

Not every footer needs to be fixed.

If the action is naturally part of the document, form, or content flow, keep it inside the scrollable region.

Choose based on the interaction, not visual preference alone.

---

## 12. Safe Areas and Scroll Insets

Scrolling must work with the safe-area strategy defined in `safe-areas.md`.

Check:
- Top content does not collide with the status bar or camera cutout.
- Bottom content is not hidden behind the home indicator or navigation bar.
- Fixed bottom actions account for the bottom inset.
- Scroll indicators do not overlap important content.
- Safe-area padding is not applied twice.
- Content can scroll fully into view behind fixed UI when appropriate.

Understand the ownership of insets.

For example, if the screen container already applies bottom safe-area padding, do not add the same inset again to the scroll content without a reason.

On iOS, understand how `contentInsetAdjustmentBehavior` interacts with safe areas and `contentContainerStyle`.

Do not mix automatic inset adjustment and manual inset padding blindly.

---

## 13. Keyboard and Scrollable Forms

Forms need special attention because the keyboard reduces the visible viewport.

The agent should inspect:
- Whether the focused input remains visible.
- Whether the user can scroll to the final field.
- Whether the submit action is hidden by the keyboard.
- Whether the screen resizes or shifts unexpectedly.
- Whether dismissing the keyboard restores the original layout.
- Whether the scroll position jumps when focusing an input.

`KeyboardAvoidingView` can adjust height, position, or padding when the keyboard appears.

```tsx
<KeyboardAvoidingView
  style={{ flex: 1 }}
  behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
  keyboardVerticalOffset={headerOffset}
>
  <ScrollView
    keyboardShouldPersistTaps="handled"
    contentContainerStyle={styles.formContent}
  >
    <FormFields />
  </ScrollView>
</KeyboardAvoidingView>
```

The correct behavior and offset depend on the screen hierarchy and platform.

Do not copy the same `keyboardVerticalOffset` into every screen.

### Keyboard interaction

Understand the `keyboardShouldPersistTaps` options:
- `never`: tapping outside a focused input dismisses the keyboard, and the child does not receive that tap.
- `always`: taps are passed through to children without automatically dismissing the keyboard.
- `handled`: taps handled by children are not intercepted to dismiss the keyboard.

Choose the behavior that matches the form interaction.

### Focused input visibility

For long forms:
- Ensure focused inputs can scroll into view.
- Use appropriate scroll-to-input behavior when necessary.
- Keep validation messages visible.
- Avoid placing inputs behind fixed footers.
- Test with the keyboard open, not only with the keyboard closed.

Do not assume `KeyboardAvoidingView` alone solves every keyboard issue.

---

## 14. Scroll Gesture Conflicts

Scrolling interacts with touch responders and gesture-driven components.

Inspect interactions involving:
- Bottom sheets.
- Swipeable rows.
- Horizontal carousels.
- Nested scroll regions.
- Drag-and-drop interactions.
- Maps.
- Sliders.
- Pull-to-refresh.
- Long-press actions.

A gesture should have a clear owner.

Examples:
- A vertical drag inside a bottom sheet should scroll the content when appropriate.
- A horizontal swipe in a carousel should not accidentally trigger the vertical feed.
- A swipeable list row should not make normal vertical scrolling difficult.
- A bottom sheet should not become impossible to dismiss because its content consumes every gesture.

When gesture behavior is complex, inspect the existing gesture-handler and bottom-sheet libraries before changing the hierarchy.

Do not introduce custom gesture logic when the existing library already handles the interaction.

Test gesture conflicts on actual iOS and Android devices.

---

## 15. Overflow and Clipping

Understand the difference between:
- Content that should scroll.
- Content that should wrap.
- Content that should be clipped.
- Content that should remain visible outside its parent.

### overflow: hidden

Use clipping intentionally:
- Rounded media containers.
- Image masks.
- Decorative elements.
- Controlled card compositions.

Do not apply `overflow: hidden` to a parent simply to hide an unexpected layout problem.

It may clip:
- Shadows.
- Badges.
- Menus.
- Tooltips.
- Animated elements.
- Focus indicators.
- Elements positioned outside the parent.

### Shadows and scroll containers

A parent with clipping may cut off child shadows.

If a card shadow disappears at the edge of a scroll container:
1. Inspect the parent hierarchy.
2. Identify which view is clipping.
3. Separate the clipping responsibility from the shadow responsibility where possible.
4. Preserve rounded image clipping without unnecessarily clipping the entire card.

Do not remove all clipping if it causes images to escape rounded corners.

### Text and content overflow

Avoid fixed-height containers that truncate dynamic content.

Check:
- Long titles.
- Multiline descriptions.
- Large accessibility font sizes.
- Localized strings.
- User-generated content.
- Narrow devices.

Allow content to grow unless the design intentionally uses a constrained region with a clear expansion or truncation behavior.

---

## 16. Empty, Loading, and Error States

A scrollable screen needs intentional behavior when there is no content.

### Empty state

- Use `ListEmptyComponent` for list-based screens.
- Center the empty state when appropriate.
- Do not let a small empty state look awkwardly stuck to the top.
- Preserve pull-to-refresh if refreshing is a meaningful recovery action.
- Make the next action obvious when one exists.

### Initial loading

- Avoid rendering a blank screen while data loads.
- Use skeletons or loading indicators that fit the screen's design system.
- Avoid rendering a full list of fake rows unless the design intentionally uses skeleton placeholders.

### Error state

- Explain what failed.
- Provide a retry action where possible.
- Preserve previously loaded content when appropriate.
- Avoid replacing useful existing content with a full-screen error for a failed background refresh.

### Pagination loading

Use a footer indicator for additional pages instead of replacing the entire screen with a loading state.

---

## 17. Chat and Inverted Lists

Chat interfaces have different scrolling expectations.

Consider:
- New messages arriving while the user is reading older messages.
- Whether the user is already near the bottom.
- Whether to auto-scroll when a new message arrives.
- Whether older messages load when scrolling upward.
- Whether inserting older messages changes the visible position.
- Whether the keyboard covers the composer.
- Whether message heights change after images or attachments load.

`maintainVisibleContentPosition` can help preserve the visible position when content is inserted before the currently visible content.

Use it only after understanding the list structure and its caveats.

Do not automatically scroll to the bottom every time a new message arrives.

If the user has scrolled up to read older messages, preserve their position and provide a way to jump to the latest message.

---

## 18. Accessibility and Scroll Behavior

Scrolling must remain usable with accessibility features enabled.

Check:
- Touch targets remain large enough.
- Screen readers can reach important content.
- Focus order follows the visual and logical order.
- Focused elements are not hidden behind fixed actions.
- Dynamic text does not become clipped.
- Horizontal scrolling is not the only way to access essential actions.
- Important controls are not hidden behind gesture-only interactions.

Do not sacrifice accessibility to preserve a fixed-height visual composition.

Test with larger font sizes and screen readers when the screen contains important interactive content.

---

## 19. Platform Differences

Do not assume iOS and Android scrolling behavior is identical.

Inspect:
- Bounce behavior.
- Overscroll behavior.
- Scroll indicators.
- Keyboard resizing and positioning.
- Safe-area and system-bar interactions.
- Nested scrolling.
- Pull-to-refresh appearance.
- Gesture conflicts.
- Edge-to-edge layouts.

Use platform-specific behavior only when it solves a real platform difference.

Avoid unnecessary `Platform.OS` branches that make the layout harder to maintain.

The goal is consistent usability, not necessarily pixel-identical platform behavior.

---

## 20. Common Anti-Patterns

Avoid:

- Using `ScrollView` for a very large repeated collection.
- Using `FlatList` for a tiny static screen without a reason.
- Forgetting bounded height in a scroll hierarchy.
- Putting a vertical virtualized list inside another vertical virtualized list without a clear reason.
- Using array indices as keys for mutable collections.
- Keeping persistent item state only inside virtualized rows.
- Forgetting `extraData` when rendering depends on external state.
- Blindly tuning virtualization props.
- Enabling `removeClippedSubviews` without testing.
- Adding arbitrary fixed heights to dynamic content.
- Applying safe-area insets twice.
- Placing fixed actions over content without bottom clearance.
- Allowing the keyboard to cover important inputs or actions.
- Creating custom gestures when existing components already handle them.
- Automatically scrolling to the bottom when the user is reading older content.
- Using `overflow: hidden` to conceal layout bugs.
- Hiding essential content inside horizontal carousels.
- Adding nested scrolling regions without a clear interaction model.
- Rendering a permanent loading spinner after pagination is complete.

---

## 21. Refinement Workflow

When reviewing an existing screen:

1. Identify the intended scrollable regions.
2. Inspect the parent layout and confirm bounded height.
3. Identify whether the screen uses `ScrollView`, `FlatList`, or `SectionList`.
4. Check whether the selected component matches the amount and structure of content.
5. Inspect content sizing, spacing, and short-content behavior.
6. Check headers, footers, sticky elements, and fixed actions.
7. Inspect safe-area and keyboard interactions.
8. Test horizontal and nested gesture behavior.
9. Inspect list keys, row state, and external dependencies.
10. Check loading, empty, error, refresh, and pagination states.
11. Test dynamic content and accessibility font scaling.
12. Test on both iOS and Android.
13. Profile performance before introducing optimizations.
14. Preserve existing behavior that is already working.

Do not redesign a screen simply because its scrolling implementation differs from personal preference.

---

## 22. Validation Checklist

Before considering scrolling and overflow complete, verify:

- [ ] The correct scrolling component is being used.
- [ ] Every scroll container has a bounded layout.
- [ ] Content can grow without being clipped.
- [ ] Short content is positioned intentionally.
- [ ] Large collections use virtualization.
- [ ] List items have stable keys.
- [ ] Persistent row state survives virtualization.
- [ ] External list dependencies update correctly.
- [ ] Headers, footers, and separators behave correctly.
- [ ] Sticky headers do not overlap system UI.
- [ ] Horizontal carousels feel intentional.
- [ ] Pagination does not trigger duplicate requests.
- [ ] Pull-to-refresh has correct loading and failure behavior.
- [ ] Fixed actions do not cover the final content.
- [ ] Safe areas are handled exactly once.
- [ ] Keyboard interactions keep inputs and actions accessible.
- [ ] Gesture interactions do not conflict.
- [ ] Overflow clipping does not hide important UI.
- [ ] Empty, loading, and error states are designed.
- [ ] Chat scrolling preserves user context.
- [ ] Accessibility font scaling does not break the layout.
- [ ] Both iOS and Android have been tested.
- [ ] Performance changes are based on observed problems.

---

## Core Principle

Scrolling should feel like a natural extension of the layout, not a workaround for it.

Choose the right scrolling model, preserve content visibility, respect interaction boundaries, and optimize only when there is a real performance problem.

A good scrolling experience lets users move through content without thinking about the mechanics behind it.
