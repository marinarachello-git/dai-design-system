---
id: dropdown
name: Dropdown
version: 0.3.0
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: complete
  implementation: not_started
  docs_guidance: complete
figma: https://www.figma.com/design/qorF02tS7JvhGVtgM3atPx/CRD-DS-workflow-starter--Copy-?node-id=2015-358
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-22
---

# CRD: Dropdown

---

# 1 · Requirements

## Purpose

A form control for choosing one value from a known list of options, listed in a menu that opens
from the field.

## Scope

**In scope:**

* Choosing a single value from a flat list of options
* A label and helper text owned by Dropdown
* Web, responsive across desktop, tablet and mobile

**Out of scope:**

* Running an action from a list ("Duplicate", "Delete"): a future Menu
* Choosing several values: a future Multi-select, or checkboxes
* Typing to search or filter the options: a future Combobox
* Lists of 2 to 4 options: a Radio group
* Options grouped under headings: not supported; raise an amendment when a product needs it

## Anatomy

* **Label**: names what is being chosen. Can be visually hidden
* **Field**: the closed box that takes focus and opens the menu
* **Leading icon** (optional): an icon at the start of the field
* **Value**: the selected option's text, or the placeholder when nothing is selected
* **Chevron**: at the end of the field, showing whether the menu is open
* **Helper text** (optional): guidance below the field
* **Error message**: shown in the error state
* **Menu**: the floating panel that lists the options
* **Option**: one row in the menu
* **Check icon**: marks the selected option

## Functional requirements

* F1: Dropdown holds at most one selected option. Selecting an option replaces the previous one
* F2: The value shows the selected option's text, or the placeholder when no option is selected
* F3: A selected option can be replaced, never cleared back to the placeholder
* F4: Dropdown comes in medium and small sizes. Medium is the default
* F5: The leading icon is off by default
* F6: The label is required
* F7: The label can be visually hidden
* F8: The helper text is optional
* F9: The menu lists the options in the order the consumer supplies them

## States

* S1: The field has six states: default, hover, focus, open, error and disabled
* S2: In the error state, the error message replaces the helper text
* S3: In the disabled state, the field can't take focus or open the menu
* S4: An option has three states: default, highlighted and selected. Highlighted is the option
  the pointer or keyboard is on
* S5: An option can be highlighted and selected at once
* S6: The selected option shows the check icon and a tinted background
* S7: The chevron points down while the menu is closed and up while it's open

## Behaviour

* B1: Clicking the field opens the menu
* B2: Pressing Enter, Space or Down arrow on the focused field opens the menu
* B3: When the menu opens, the selected option is highlighted, or the first option if none is
  selected
* B4: Home and End move the highlight to the first and last option
* B5: Typing characters moves the highlight to the next option whose text starts with them
* B6: Clicking an option, or pressing Enter on the highlighted option, selects it and closes the
  menu
* B7: Pressing Tab while the menu is open selects the highlighted option, closes the menu and
  moves focus to the next focusable element
* B8: Pressing Escape, or clicking outside Dropdown, closes the menu without changing the value
* B9: The menu opens below the field, or above it when there isn't room below
* B10: The menu has a maximum height and scrolls when its options exceed it
* B11: The highlighted option is always scrolled into view
* B12: The menu is never narrower than the field, and grows wider to fit long options
* B13: The menu renders above all other content and isn't clipped by a scrolling or clipping
  ancestor, such as a table, modal or drawer
* B14: [review] On opening, the menu fades in and slides out from the field, and the chevron
  turns to point up. Closing reverses both
* B15: Under reduced motion, the menu only fades, and the chevron changes direction without
  turning

## Content

* C1: With no option selected and no placeholder supplied, the value shows the translated
  default placeholder "Select"
* C2: A placeholder supplied by the consumer replaces the default
* C3: An option's text wraps onto as many lines as it needs and is never truncated
* C4: The value stays on one line and truncates with an ellipsis

## Accessibility

* A1: The field has `role="combobox"` and `aria-haspopup="listbox"`
* A2: The field's `aria-expanded` is `true` while the menu is open and `false` while it's closed
* A3: The menu has `role="listbox"`; each option has `role="option"`
* A4: The selected option has `aria-selected="true"`; every other option has
  `aria-selected="false"`
* A5: While the menu is open, focus stays on the field, which points to the highlighted option
  with `aria-activedescendant`
* A6: After a selection by click or Enter, or a close by Escape or outside click, focus is on the
  field
* A7: The field's accessible name is the label's text, including when the label is visually
  hidden
* A8: The value is announced in full, even when it's truncated (C4)
* A9: The chevron, leading icon and check icon are decorative and hidden from assistive
  technology

## Integration

**Composition rules:**

None.

**Children:**

None. Icons come from the Icons page.

**Used in:**

Forms · filter and toolbar rows · tables · modals and drawers

## Ruled out

* Native `<select>`: the open menu can't be styled, so the option design and check icon couldn't
  be built
* Native picker on touch, custom menu elsewhere: two builds and two behaviours to keep in step
* Disabled options: see Design decisions
* A clear button: a value is replaced, not cleared; a "None" option covers "no value"
* Tab closing without selecting: departs from the W3C select pattern that keyboard and screen
  reader users expect
* Focus moving into the menu: focus then has to be returned on close, and screen reader support
  is uneven
* A large size: no evidenced need for a web-only system
* Option icons and option descriptions: no evidenced need yet
* Read-only and loading states: no evidenced need yet
* Truncating options in the menu: people couldn't read a long option before choosing it
* Wrapping the value in the field: the field would grow taller and break alignment in rows
* No menu animation: the menu would look detached from its field
* A shared Field component for label and helper text: needs its own CRD first, for no gain while
  Dropdown is the only input

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| size | Variant | medium | medium, small | |
| state | Variant | default | default, hover, focus, open, error, disabled | Hover, focus and open come from interaction (S1); only error and disabled are set by the consumer |
| filled | Variant | false | false, true | Figma-only — don't build. Shows the placeholder or a chosen value (F2) |
| Show label | Boolean | true | | Off hides the label visually; it still names the field (A7) |
| Label | Text | Label | | |
| Show leading icon | Boolean | false | | |
| Leading icon | Instance swap | icon/pin | Icons | |
| Placeholder | Text | Select | | Replaces the default placeholder (C1, C2) |
| Value | Text | Option 2 | | |
| Show helper text | Boolean | false | | |
| Helper text | Text | Helper text | | |
| Error message | Text | Choose an option | | Shown in the error state only (S2) |

## Design decisions

* 2026-12-21: Custom menu, following the W3C select-only combobox pattern, so the menu matches
  the design in every browser
* 2026-12-21: Label and helper text belong to Dropdown, not a shared Field component. Text field
  should follow this when it's written
* 2026-12-21: Menu and option are parts of Dropdown, not separate components (`composition:
  basic`). Pull them out when a Menu or Combobox needs them
* 2026-12-21: Options have no disabled state; consumers leave unavailable options out, because
  they're noise in the list. Designer's call over the recommendation to allow disabled options
* 2026-12-21: Small size is for dense layouts: filter rows and tables (F4)
* 2026-12-21: The label can be hidden (F7) so Dropdown fits filter rows and table cells
* 2026-12-21: Dropdown binds a new `input` Component token set, because inputs carry many
  states; Text field should reuse it. Designer's call, closing the tokens open question
* 2026-12-21: `input` tokens name the part (field, option) where the convention puts a variant,
  because Dropdown has no variants in that sense
* 2026-12-21: Dropdown uses DAI's own colours, not the concept's, which came from another
  library
* 2026-12-21: The highlighted option has a neutral fill plus a focus-colour start edge, so the
  keyboard position meets non-text contrast while the text stays readable
* 2026-12-21: The selected option has the accent tint and the check icon, so it stays distinct
  from the highlighted one when both apply (S5, S6)
* 2026-12-21: The leading icon defaults to a pin, added to the Icons page for location fields

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* Someone picks one value from a list of about five or more known options, in a form, a filter
  row, a table cell, or a modal or drawer
* Space is tight, and showing every option at once would crowd the layout

**When not to use:**

* 2 to 4 options: use a Radio group, so every choice is visible
* Running an action: use a Menu, which keeps no selected value
* Choosing several values: use a Multi-select, or checkboxes for a short list
* Long lists people would rather search, such as countries or people: use a Combobox
* Grouped options under headings: not supported yet; flatten the list or raise an amendment

**Patterns:**

* Medium size in forms; small in filter rows and tables
* Avoid the small size on screens people mostly use by touch: it's a small target for a finger
* Keep the label visible in forms. Hide it only in filter rows and table cells, where a column
  header or nearby text already says what it is
* Use the leading icon only where it helps people recognise the field faster, such as a pin for
  location. Never for decoration
* Where "none" is a valid answer, add a "None" option: a chosen value can't be cleared (F3)
* Leave unavailable options out rather than showing them

**Content:**

* The label names what is being chosen, as a noun: "Country", not "Select your country"
* Override the default placeholder only when a specific one helps: "Choose a size"
* Keep options short and scannable: the field truncates long ones (C4)
* The error message says how to fix the problem ("Choose a delivery slot"), not only that
  something is wrong

## Gotchas

* A hidden label still needs real text: screen readers announce it as the field's name, so an
  empty one leaves the field unnamed (A7)
* Tab picks the highlighted option: someone arrowing through the menu and tabbing away changes
  the value, and form logic should treat that as a choice (B7)
* Don't build a "filled" prop: the field shows the placeholder or the chosen option on its own
  (Properties in Figma, filled)
* Inside a table, modal or drawer, a menu built inside the clipping container gets cut off at
  its edge (B13)
