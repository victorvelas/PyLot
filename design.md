# Pylot — Design Guidelines

## 1. Design Philosophy

Pylot should have a clean, elegant, sober, and professional visual identity.

The design must communicate simplicity, precision, and quality without feeling generic, overly decorative, or unnecessarily complex.

The interface should follow these principles:

- **Minimalism:** Avoid unnecessary visual elements and decorative effects.
- **Elegance:** Use balanced proportions, refined typography, and carefully selected colors.
- **Clarity:** Prioritize readability, visual hierarchy, and intuitive navigation.
- **Consistency:** Maintain a cohesive visual language throughout the application.
- **Functionality:** Every visual element should serve a clear purpose.

The overall aesthetic should feel modern and sophisticated, without being flashy or excessively colorful.

## 2. Visual Identity

Pylot should use a restrained and neutral color palette.

The interface must rely primarily on neutral tones, using accent colors sparingly to highlight important actions and information.

### 2.1 Color Palette

Use the following palette as the initial design foundation.

**Primary Colors**
- Primary: `#64748B`
- Primary Hover: `#475569`
- Primary Foreground: `#FFFFFF`

**Light Theme**
- Background: `#F8FAFC`
- Surface: `#FFFFFF`
- Surface Secondary: `#F1F5F9`
- Border: `#E2E8F0`
- Text Primary: `#1E293B`
- Text Secondary: `#64748B`
- Text Muted: `#94A3B8`

**Dark Theme**
- Background: `#0F172A`
- Surface: `#1E293B`
- Surface Secondary: `#273449`
- Border: `#334155`
- Text Primary: `#F8FAFC`
- Text Secondary: `#CBD5E1`
- Text Muted: `#94A3B8`

**Semantic Colors**
- Success: `#16A34A`
- Warning: `#D97706`
- Error: `#DC2626`
- Information: `#0284C7`

Semantic colors should only be used when their meaning is relevant.

### 2.2 Color Usage

- Neutral colors should dominate the interface.
- Primary colors should be reserved for important actions and selected states.
- Avoid excessive use of accent colors.
- Do not use gradients as a default decorative element.
- Maintain sufficient contrast between text and backgrounds.
- Both light and dark themes must preserve the same visual identity.

## 3. Typography

Typography should be modern, clean, and highly readable.

- Preferred font family: Inter.
- Use consistent font weights throughout the application.
- Headings should use medium or semibold weights.
- Body text should generally use regular weight.
- Avoid excessively large headings.
- Use typography to establish hierarchy rather than relying on color alone.

Suggested font weights:
- Regular: 400
- Medium: 500
- Semibold: 600
- Bold: 700

## 4. Layout and Spacing

The interface should feel organized, spacious, and balanced.

- Use consistent spacing throughout the application.
- Prefer whitespace over unnecessary visual separators.
- Group related elements logically.
- Avoid overcrowded interfaces.
- Maintain consistent alignment between components.
- Use flexible layouts that adapt to different window sizes.

Use a consistent spacing scale based on multiples of 4px.

Suggested spacing values:
- 4px: Minimal spacing.
- 8px: Compact spacing.
- 12px: Small spacing.
- 16px: Standard spacing.
- 24px: Section spacing.
- 32px: Large section spacing.
- 48px: Major layout separation.

## 5. Components

All components should follow a consistent visual language.

### 5.1 Buttons

- Use simple and recognizable button styles.
- Primary buttons should be visually distinguishable.
- Secondary actions should be less prominent.
- Use subtle hover and active states.
- Avoid excessive shadows and decorative effects.
- Disabled buttons must be visually distinguishable.

### 5.2 Inputs

- Inputs should have clean and minimal styling.
- Use subtle borders and consistent corner radii.
- Focus states must be clearly visible.
- Validation messages should be concise and easy to understand.
- Maintain consistent heights and internal spacing.

### 5.3 Cards and Containers

- Use subtle borders to distinguish surfaces.
- Avoid excessive shadows.
- Prefer clean surfaces over heavily decorated cards.
- Use consistent internal padding.
- Do not wrap every piece of information in a separate card.

### 5.4 Navigation

- Navigation should be intuitive and predictable.
- Clearly indicate the currently selected section.
- Avoid unnecessary navigation elements.
- Use recognizable icons when they improve usability.
- Keep navigation visually discreet.

#### Left sidebar navigation pattern

- The application uses a persistent left sidebar for primary navigation. The right-hand content column holds the page header, main content, and footer and scrolls independently, while the sidebar stays full height.
- Desktop (`>= 768px`, Tailwind `md` breakpoint): the sidebar is expanded by default at 240px (`w-60`). A collapse toggle at the bottom of the sidebar switches to a 64px (`w-16`) icon-only rail. The expanded sidebar shows a compact **PyLot** wordmark at the top; the collapsed rail shows a **"P"** monogram.
- Mobile (`< 768px`): the sidebar is hidden by default and replaced by a simple full-width top header bar in the right column (`--surface` background, `--border` bottom edge, 56px tall) containing a bordered menu button and the "PyLot" wordmark. The menu button opens the sidebar as a left overlay drawer with a backdrop. The drawer closes via its close button, backdrop click, `Escape`, or selecting a destination, and closes automatically when the viewport reaches desktop width.
- Sidebar surface: `bg-surface` with a `border-border` right edge. Navigation items use `text-text-secondary` with `hover:bg-surface-secondary hover:text-text-primary`; the active item uses `bg-surface-secondary text-text-primary` plus a subtle `bg-primary` left indicator, an `aria-current="page"` state, and an accessible label/tooltip when collapsed.
- Navigation icons are monochrome 20px (`h-5 w-5`) Lucide icons bundled offline; icons are decorative (`aria-hidden`) when text or an accessible label is present.
- Collapsed/expanded and mobile drawer states are in-memory only and reset on each app launch.
- Focus states use the standard `focus-visible:ring-2 focus-visible:ring-primary/20` pattern; transitions use 150ms–200ms durations.

### 5.5 Dialogs and Modals

- Dialogs should have clear titles and actions.
- Use appropriate spacing between elements.
- Avoid unnecessary visual complexity.
- Important actions should be easy to identify.
- Destructive actions must be clearly distinguished.

## 6. Icons

- Prefer Lucide icons for interface elements.
- Use consistent icon sizes and stroke weights.
- Icons should communicate meaning and improve usability.
- Avoid mixing different icon libraries.
- Do not use icons purely for decoration when they provide no functional value.

## 7. Borders, Shadows and Radius

Visual effects should be subtle and purposeful.

- Prefer borders over prominent shadows.
- Use shadows sparingly to establish elevation.
- Avoid excessive rounded corners.
- Maintain consistent corner radii.

Suggested border radius:
- Small elements: 4px.
- Standard components: 6px.
- Cards and containers: 8px.
- Dialogs: 10px.

## 8. Interactions and Feedback

Interactions should feel responsive, predictable, and unobtrusive.

- Provide clear hover, focus, active, and disabled states.
- Use subtle transitions for interactive elements.
- Avoid excessive animations.
- Provide visual feedback for loading operations.
- Display clear success and error messages.
- Interactive elements must communicate their functionality.

Animations should generally be short and subtle, typically between 150ms and 200ms.

## 9. Responsive Design

Although Pylot is a desktop application, its interface must adapt to different window sizes.

- Avoid fixed dimensions whenever they are unnecessary.
- Prevent horizontal overflow.
- Preserve usability when the application window is resized.
- Maintain appropriate spacing at smaller resolutions.
- Ensure dialogs and content remain accessible.

## 10. Accessibility

Accessibility must be considered throughout the design process.

- Maintain sufficient color contrast.
- Use semantic HTML elements.
- Provide visible keyboard focus indicators.
- Ensure interactive elements are keyboard accessible.
- Do not rely exclusively on color to communicate information.
- Use appropriate labels for form controls.

## 11. Design Consistency Rules

The following rules must be respected:

- Do not introduce arbitrary colors or typography.
- Do not create new component styles when an existing pattern can be reused.
- Do not use decorative elements without a clear purpose.
- Avoid excessive use of cards, shadows, borders, and gradients.
- Maintain consistency between all application screens.
- Prefer simplicity and clarity over visual complexity.
- When introducing a new design pattern, ensure it aligns with the established visual identity.

## 12. Final Design Principle

Pylot should feel elegant without trying too hard to look elegant.

Every visual decision must contribute to a clean, coherent, and professional experience.

**Less decoration, more intention.**