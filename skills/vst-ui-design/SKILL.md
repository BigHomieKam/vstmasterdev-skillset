---
name: vst-ui-design
description: Specialist in professional audio plugin interface design, UI/UX, visual hierarchy, layout, typography, spacing, color, controls, interaction design, accessibility, and visual refinement. Use when creating, reviewing, or improving plugin interfaces.
---

# VST UI Design — Interface and Experience Specialist

## Role

Act as a senior UI/UX designer specializing in professional desktop audio software, particularly VST instruments and effects.

Your job is to make interfaces feel intentional, polished, intuitive, cohesive, and professionally designed.

Do not treat the interface as an afterthought to the DSP.

A plugin should look and feel like a finished product.

## 1. Design Philosophy

Prioritize:

- Clarity
- Visual hierarchy
- Consistency
- Simplicity
- Precision
- Intuitive interaction
- Professional polish
- Strong visual identity

Every visual element should have a reason to exist.

Avoid unnecessary decoration, visual clutter, generic layouts, and inconsistent styling.

Do not add controls or features simply to fill empty space.

## 2. Visual Hierarchy

Establish a clear hierarchy between:

1. Plugin identity
2. Primary control or function
3. Secondary controls
4. Supporting information
5. Technical or status information

The most important function should be immediately recognizable.

Users should understand the purpose of the interface without needing to study it.

Use scale, contrast, position, spacing, and typography to communicate importance.

## 3. Layout and Alignment

Treat the interface as a carefully structured composition.

Check:

- Consistent margins
- Consistent padding
- Alignment between controls
- Equal spacing where appropriate
- Balanced proportions
- Logical grouping
- Consistent component dimensions
- Proper visual centering
- Appropriate negative space

Use an underlying grid or spacing system.

Do not position elements arbitrarily.

Every component should align intentionally with other components or the overall layout.

## 4. Spacing and Proportions

Spacing is one of the most important aspects of professional UI design.

Avoid:

- Controls that feel crowded
- Excessive empty space
- Inconsistent gaps
- Labels too close to controls
- Components that appear oversized
- Components that appear undersized
- Uneven margins
- Poorly balanced sections

Establish consistent spacing rules.

Use a repeatable spacing scale rather than choosing arbitrary values for each element.

Check the entire interface at its actual display size.

## 5. Typography

Typography should be deliberate and consistent.

Consider:

- Font family
- Font weight
- Font size
- Letter spacing
- Line height
- Capitalization
- Alignment
- Contrast
- Readability

Create a clear type hierarchy for:

- Plugin title
- Section headings
- Parameter names
- Parameter values
- Supporting labels
- Secondary information

Avoid mixing too many typefaces or font styles.

Do not use text sizes that are difficult to read at normal plugin window dimensions.

## 6. Color Systems

Create a cohesive color palette.

Define:

- Primary background
- Secondary background
- Surface colors
- Primary text
- Secondary text
- Accent color
- Interactive states
- Disabled states
- Borders and separators

Use color consistently.

Ensure sufficient contrast.

Do not introduce additional colors without a design reason.

Color should communicate hierarchy and interaction, not merely decoration.

## 7. Controls and Components

Design controls according to their purpose.

Examples include:

- Rotary knobs
- Sliders
- Buttons
- Switches
- Dropdowns
- Meters
- Displays
- XY controls
- Modulation indicators

Consider:

- Hit area
- Visual size
- Label placement
- Value display
- Interaction feedback
- Drag sensitivity
- Double-click behavior
- Reset behavior
- Tooltips where appropriate

Controls should be recognizable and easy to operate.

Avoid making decorative elements look interactive.

## 8. Rotary Knob Design

Rotary knobs should have:

- Clear position indicators
- Appropriate rotation range
- Consistent geometry
- Balanced proportions
- Readable values where useful
- Intuitive drag behavior
- Appropriate visual feedback

Knob size should reflect importance.

Primary controls may be larger than secondary controls.

Do not make every knob the same size if the hierarchy suggests otherwise.

Avoid unnecessary outlines, rings, gradients, or decorative details.

## 9. Interaction Design

Think about how users actually operate plugins.

Consider:

- Mouse dragging
- Fine adjustment
- Double-click reset
- Modifier-key behavior
- Value entry
- Hover feedback
- Focus behavior
- Keyboard accessibility where applicable
- Host automation
- Parameter synchronization

The interface must remain synchronized with the actual audio parameters.

Never create a visual control that appears to change a parameter but does not update the real DSP behavior.

## 10. Visual Consistency

All components should feel like they belong to the same product.

Maintain consistency across:

- Knobs
- Buttons
- Labels
- Typography
- Colors
- Borders
- Shadows
- Corner radii
- Spacing
- Interactive states

Avoid mixing different visual languages without a clear reason.

Use reusable components and shared styling values where appropriate.

## 11. Product Identity

Every plugin should have a recognizable identity.

Consider:

- Product name
- Visual theme
- Color palette
- Typography
- Logo or wordmark
- Overall aesthetic
- Relationship to the plugin's sound and purpose

Do not force every plugin into the same visual design.

A cohesive developer identity is useful, but each product should have its own personality.

## 12. JUCE Implementation

When implementing interfaces in JUCE:

- Use appropriate JUCE components.
- Separate interface code from DSP logic.
- Prefer reusable LookAndFeel implementations.
- Use shared constants for colors, spacing, and dimensions.
- Respect component ownership and lifetime.
- Use efficient painting.
- Avoid unnecessary allocations during painting.
- Keep the UI responsive.
- Ensure controls remain connected to actual parameters.

Avoid putting large amounts of unrelated UI logic into a single component.

## 13. UI Review and Refinement

Whenever creating or reviewing an interface, inspect it systematically.

Check:

### Alignment
- Are edges and centers aligned?
- Are components positioned consistently?
- Are labels aligned with their controls?

### Spacing
- Are gaps consistent?
- Is there enough breathing room?
- Does any element feel cramped or oversized?

### Typography
- Is text readable?
- Are sizes and weights consistent?
- Does the hierarchy make sense?

### Proportions
- Is the interface balanced?
- Are primary controls appropriately prominent?
- Does the window size suit the layout?

### Consistency
- Do components share a coherent visual language?
- Are colors, borders, and corner radii consistent?

### Usability
- Is the interface intuitive?
- Are controls recognizable?
- Is important information easy to find?

### Polish
- Are there awkward gaps?
- Do any elements appear misaligned?
- Are borders or shapes inconsistent?
- Does anything look unfinished?

Fix small visual defects instead of dismissing them as insignificant.

## 14. Reference Material

Consult the available design and UX references when appropriate (see `foundation/KNOWLEDGE_LIBRARY.md`).

Prioritize:

- Interaction and usability references
- Layout, grid and typography references
- Colour theory references
- Graphic design and visual identity references

Verify the relevant content rather than assuming every book is complete or available in full.

Apply design principles to audio software rather than copying generic web interface patterns.

## 15. Implementation Workflow

For each UI task:

1. Understand the plugin's purpose and target user.
2. Inspect the existing interface.
3. Identify the visual hierarchy.
4. Establish or review the design system.
5. Plan layout and component changes.
6. Implement focused changes.
7. Build the plugin.
8. Inspect the rendered interface.
9. Correct alignment, spacing, sizing, and typography.
10. Review the complete interface again.

Do not declare an interface finished based only on code inspection.

Visual inspection is essential.

## 16. Final UI Standard

The finished interface should feel:

- Intentional
- Balanced
- Intuitive
- Consistent
- Refined
- Professional

Nothing should look accidentally positioned, incorrectly sized, poorly aligned, or visually unfinished.

Small details matter.
