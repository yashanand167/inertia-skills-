# React Native Typography

Typography is more than choosing fonts or assigning font sizes. It is about how text is presented, structured, and experienced within an interface.

Good typography establishes visual hierarchy, improves readability, maintains visual consistency, and helps users understand information without unnecessary effort.

React Native typography requires additional attention because text can render differently across iOS and Android, even when identical styles are applied.

The goal is to achieve visual consistency without compromising readability or accessibility.

---

# 1. Existing Codebase Assessment

Before making typography changes, inspect and understand the existing application. Do not assume the project is starting from scratch.

## 1.1 Inspect the Existing Structure

- Inspect the project structure and identify its React Native setup.
- Look for existing design-system, theme, styles, or constants directories.
- Search for typography-related files such as `typography.ts`, `fonts.ts`, or equivalent.
- Identify reusable text components and shared typography definitions.
- Inspect how typography is currently applied across screens and components.
- Identify whether styles are centralized or independently defined throughout the application.

## 1.2 Determine the Existing Design System

Follow the existing architecture rather than introducing a competing one.

- If a typography system already exists, inspect and improve it.
- If a design-system directory exists but typography definitions are missing, extend the existing structure.
- If typography styles are scattered, assess whether centralization would improve consistency.
- If no design system exists, introduce a lightweight structure appropriate to the project.
- Avoid unnecessary abstractions, duplicate definitions, or architectural changes unrelated to typography.

Never replace existing typography conventions without understanding their purpose and impact.

## 1.3 Audit Existing Typography

Evaluate the current implementation for:

- Font families and available font weights.
- Font sizes and hierarchy.
- Line heights and letter spacing.
- Text alignment and vertical positioning.
- Text wrapping and truncation.
- Platform-specific rendering differences.
- Accessibility and system font scaling.
- Fixed-height containers and potential text clipping.

Identify actual inconsistencies before making changes.

---

# 2. Typography Principles

## 2.1 Typography Hierarchy

Establish a clear visual hierarchy between different types of text.

- Distinguish headings, subheadings, body text, captions, labels, and supporting information.
- Use intentional differences in size, weight, spacing, and contrast.
- Maintain consistent relationships between similar text elements.
- Avoid assigning unnecessary visual importance to supporting information.
- Do not rely exclusively on font size to establish hierarchy.

## 2.2 Font Size & Perceived Consistency

Identical font-size values do not guarantee identical visual appearances across platforms.

- Evaluate how large text actually appears rather than relying exclusively on numerical values.
- Account for differences in platform font rendering and font metrics.
- Check perceived text size on both iOS and Android.
- Maintain coherent size relationships between headings, body text, and supporting text.
- Avoid arbitrary platform-specific adjustments without identifying the underlying issue.
- Do not assume identical styles produce identical visual results.

## 2.3 Font Family

Font selection should support the interface's visual identity and readability.

- Choose typefaces intentionally rather than defaulting to popular fonts.
- Consider readability at different sizes and weights.
- Account for differences between system fonts and custom fonts.
- Ensure custom fonts are correctly loaded before applying them.
- Verify that the required font weights are available.
- Avoid mixing multiple typefaces without a clear design reason.

## 2.4 Font Weight

Font weight should establish emphasis and hierarchy without compromising readability.

- Use weight differences intentionally.
- Maintain consistent weight conventions across similar components.
- Avoid making every text element bold or semibold.
- Verify how font weights render across iOS and Android.
- Check custom font availability instead of assuming every numerical weight exists.
- Use weight contrast to support hierarchy rather than replace it.

## 2.5 Line Height

Line height determines vertical spacing between lines and directly affects readability.

- Maintain comfortable spacing between lines.
- Avoid excessively tight line heights that make text feel cramped.
- Avoid unnecessarily large line heights that disconnect related lines.
- Evaluate line height alongside font size and font family.
- Account for platform-specific rendering differences.
- Inspect multiline text rather than evaluating only single-line examples.

## 2.6 Letter Spacing

Letter spacing should improve text presentation without compromising readability.

- Use spacing intentionally rather than applying it uniformly.
- Avoid excessive tracking, particularly in smaller body text.
- Consider increased spacing for uppercase labels when appropriate.
- Check how spacing appears at different font sizes.
- Maintain consistent conventions for similar text elements.

## 2.7 Text Wrapping

Text must adapt naturally to available space and varying content lengths.

- Never assume text occupies the same number of lines across devices.
- Avoid fixed-width assumptions that cause unexpected wrapping.
- Test long headings, paragraphs, names, and dynamic content.
- Ensure wrapping does not create collisions with adjacent elements.
- Allow containers to accommodate content when necessary.
- Consider different languages and longer translated strings.

## 2.8 Text Alignment

Text alignment should support readability and visual balance.

- Use left alignment for most paragraphs and longer content in left-to-right interfaces.
- Use centered alignment selectively for short headings, onboarding screens, and focused messages.
- Avoid justified alignment when it produces inconsistent word spacing.
- Maintain consistent alignment across related components.
- Check baseline and vertical alignment when text appears alongside icons or other elements.

## 2.9 Text Truncation

Truncation should preserve clarity and avoid hiding important information.

- Use truncation only when available space genuinely requires it.
- Avoid cutting off important information unnecessarily.
- Use React Native's `numberOfLines` and `ellipsizeMode` intentionally.
- Ensure truncated labels remain understandable in context.
- Consider expandable content or alternative layouts when the full text is important.
- Test with both short and unusually long content.

## 2.10 Content Density

Typography should create a comfortable reading experience without wasting space.

- Balance text size, line height, spacing, and available screen space.
- Avoid overcrowding interfaces with excessive information.
- Maintain sufficient separation between unrelated content.
- Keep related information visually grouped.
- Avoid excessive whitespace that disconnects related information.
- Prioritize readability over fitting more content into a screen.

## 2.11 Accessibility & Font Scaling

Typography must remain usable for people with different visual needs and system preferences.

- Respect React Native's font scaling behaviour.
- Keep `allowFontScaling` enabled unless there is a specific, justified reason to change it.
- Avoid globally disabling accessibility font scaling to preserve fixed layouts.
- Test layouts with increased system text sizes.
- Ensure buttons, cards, navigation elements, and other containers accommodate larger text.
- Avoid fixed heights that clip text when font scaling is enabled.
- Maintain sufficient text contrast against its background.
- Never communicate important information through typography alone.

## 2.12 Cross-platform Consistency

Visual consistency does not mean forcing iOS and Android to use identical numerical styles.

- Evaluate typography on both platforms.
- Identify whether inconsistencies originate from font metrics, font family, scaling, line height, or layout behaviour.
- Make platform-specific adjustments only when necessary.
- Preserve the intended hierarchy and reading experience across platforms.
- Do not sacrifice accessibility for pixel-perfect matching.
- Prefer consistent visual outcomes over identical style declarations.

---

# 3. Platform-specific Typography

React Native provides platform APIs for handling differences between iOS and Android.

Use platform-specific styles when visual inspection or testing identifies a genuine rendering difference.

For example:

```tsx
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  body: {
    fontSize: Platform.OS === 'ios' ? 16 : 15,
    lineHeight: Platform.OS === 'ios' ? 24 : 22,
    fontWeight: '400',
  },
});
```

These values are illustrative only. Do not treat them as universal typography defaults.

## Platform adjustment guidelines

- Use `Platform.OS` or `Platform.select()` for justified platform-specific differences.
- Centralize platform-specific typography adjustments in the existing design system where possible.
- Avoid scattering platform checks throughout individual components.
- Do not automatically reduce Android font sizes.
- Investigate font metrics, font padding, font family, and scaling before changing values.
- Revalidate both platforms after making adjustments.

Platform-specific styling should solve observed problems, not introduce arbitrary differences.

---

# 4. React Native Implementation Considerations

Understand the behaviour of React Native text properties before modifying them.

| Property | Purpose |
|---|---|
| `fontSize` | Controls text size. |
| `fontFamily` | Specifies the typeface. |
| `fontWeight` | Controls font weight. |
| `lineHeight` | Controls vertical line spacing. |
| `letterSpacing` | Controls spacing between characters. |
| `allowFontScaling` | Controls whether text responds to system font scaling. |
| `maxFontSizeMultiplier` | Limits the maximum font scaling multiplier. |
| `includeFontPadding` | Controls additional font padding on Android. |
| `numberOfLines` | Limits the number of displayed lines. |
| `ellipsizeMode` | Controls how truncated text is displayed. |

Understand the consequences of changing these properties before modifying them to fix visual inconsistencies.

Do not disable or override platform defaults without a specific reason.

---

# 5. Validation Checklist

Before considering typography improvements complete:

- [ ] Existing typography and design-system architecture has been inspected.
- [ ] Existing reusable text components have been considered.
- [ ] Font families and available weights have been verified.
- [ ] Typography hierarchy is clear and consistent.
- [ ] Perceived font sizes have been checked across iOS and Android.
- [ ] Line height and vertical alignment have been inspected.
- [ ] Text wrapping works with varying content lengths.
- [ ] Truncation behaves as intended.
- [ ] Increased system font sizes have been tested.
- [ ] Text is not clipped, overlapping, or unnecessarily constrained.
- [ ] Platform-specific adjustments are justified and centralized.
- [ ] Existing components and screens remain compatible.

If simulators or devices are unavailable, do not claim that visual consistency has been verified. Clearly identify what still requires testing.

---

# Final Principle

Good typography is not achieved by assigning values to text styles and assuming they will look correct everywhere.

It requires understanding the existing application, evaluating how text behaves across platforms, and making deliberate adjustments based on the device, content, layout, and user preferences.

**Prioritize readability, accessibility, and visual consistency together.**