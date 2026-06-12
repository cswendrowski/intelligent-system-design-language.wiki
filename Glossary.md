# Glossary

An alphabetical index of ISDL keywords, field types, and common parameters. Each entry links to the full documentation.

> **Can't find what you need here?** Try the [How Do I…?](How-Do-I) task index or browse the [Fields](Fields) and [Logic Reference](Logic-Reference) pages directly.

---

## A

**`action`** — A button rendered on a character sheet that runs logic when clicked. Defined with `action <Name> { ... }`. [Docs](Basic-Logic#simple-actions)

**`actor`** — A document type that represents a character, creature, or other entity with a sheet. Defined with `actor <Name> { ... }`. [Docs](Document)

**`and`** — Logical AND operator. Both conditions must be true. [Docs](Basic-Logic#comparisons-and-conditions)

**`attribute`** — A field type storing a score with a derived modifier (e.g. D&D STR 16 / +3). Optionally add `roll:` or `function:` for a click handler. [Docs](Fields#attribute)

---

## B

**`background:`** — Parameter on `page` or `actor`/`item` that sets the decorative sheet background pattern (e.g. `bricks`, `topography`). [Docs](Document#page)

**`boolean`** — A simple yes/no checkbox field. Also valid as a `value:`-computed read-only flag. [Docs](Fields#boolean)

**`bonuses`** — A display field that shows a summary table of all damage-type bonuses from Active Effects. Used with `choice<damageType>`. [Docs](Fields#bonuses)

**`border { }`** — A theme block for setting the color, width, and corner radius of field and container borders. [Docs](Theming#grouped-component-blocks)

---

## C

**`calculator:`** — Parameter on `number` fields. Set `true` to always show the calculator button, `false` to never show it. Automatically shown when `max > 10`. [Docs](Fields#number)

**`chat`** — A block inside an action that posts a card to the Foundry chat log. `chat <Name> { ... }`. [Docs](Basic-Logic#chat-cards)

**`choice<damageType>`** — A dropdown that auto-generates Active Effects fields for damage bonuses and resistances. [Docs](Fields#choice-damagetype-wip)

**`choice<string>`** — A dropdown field with predefined string choices and rich metadata (icons, colors, extra data). [Docs](Fields#choice-string)

**`choice<DocumentType>`** — Links to a single document via a searchable dropdown instead of drag-and-drop. [Docs](Fields#document-choice)

**`choices<string>`** — A multi-select picker variant of `choice<string>`. [Docs](Fields#choices-string-multi-select)

**`choices<DocumentType>`** — Links to multiple documents via a searchable dropdown with a configurable maximum. [Docs](Fields#document-choices)

**`color:`** — Standard parameter on any field. Sets the accent color. On number fields, also colorizes the icon. [Docs](Fields#standard-parameters)

**`column`** — A layout block that stacks its children vertically. Used inside `row` to create multi-column layouts. [Docs](Document#column)

**`Combat.isMyTurn`** — Boolean expression that is true when it is this character's turn in the active combat. [Docs](Interactivity#system-integration)

**`Combat.nextTurn()`** — Advances combat to the next combatant's turn. [Docs](Interactivity#system-integration)

**`config`** — Required top-level block that sets the system ID, label, description, theme, settings, and sidecar stylesheets. [Docs](Config)

**`crit:`** — Parameter on `roll(...)` that sets the threshold for a critical-hit flag. The roll result gains `.crit = true`. [Docs](Recipes#attack-with-critical-hits)

---

## D

**`damage()`** — A function for creating typed damage objects, used with `choice<damageType>` fields. [Docs](Fields#choice-damagetype-wip)

**`damageTrack`** — A World of Darkness–style click-to-fill damage track with named severity buckets. [Docs](Fields#damage-track)

**`date`** — A field that stores a real-world date value. [Docs](Fields#date-time-and-datetime)

**`datetime`** — A field that stores both a date and time. [Docs](Fields#date-time-and-datetime)

**`death status`** — Prefix on a `status` declaration that marks it as the death effect (applied when HP ≤ 0). Only one per actor. [Docs](Keywords-and-Journals#status-effects)

**`default:`** — Parameter on `actor`/`item` declarations. `default: true` makes this the pre-selected type when creating a new document. [Docs](Document#document-parameters)

**`die`** — A field that stores a single die value (d4, d6, d8…) with smart step operations. [Docs](Fields#die-field)

**`dice`** — A field that stores a dice-pool expression like "2d6". [Docs](Fields#dice-field)

**`disabledText { }`** — A theme block that controls the color and size of read-only (play-mode) text. [Docs](Theming#readable-play-mode)

**`display:`** — Parameter on `money` fields. Controls how multi-denomination currency is shown (`breakdown`, `primary`, `consolidated`). [Docs](Fields#money)

---

## E

**`each`** — Loop keyword. `each item in self.Equipment { ... }` iterates over a collection or range. [Docs](Advanced-Logic#each-loops)

**`edit`** — Visibility shorthand. The field or action is only visible in Edit Mode. [Docs](Fields#visibility-shorthand-prefixes)

**`elevation:`** — Not a direct ISDL keyword; control section card elevation (shadow) via the sidecar stylesheet or `theme:` overrides. [Docs](Theming#theming-layout-containers)

**`equals`** — Preferred equality comparison operator (alternative: `==`). [Docs](Basic-Logic#comparisons-and-conditions)

**`eternal`** — Declares an immutable constant variable inside an action or function. [Docs](Basic-Logic#variables)

**`exists`** — Checks whether an optional field has a value. Use `self.Field exists` before accessing it. [Docs](Advanced-Logic#logical-operators)

---

## F

**`fields:`** — Parameter on `table` that lists which columns to display by default (bare identifiers, not quoted). [Docs](Fields#table-field)

**`flavor`** — Line inside a `chat { }` block that renders as the card's flavor text at the top. [Docs](Basic-Logic#chat-cards)

**`fleeting`** — Declares a mutable temporary variable inside an action or function. [Docs](Basic-Logic#variables)

**`font { }`** — A theme block that sets the body font family and base size. [Docs](Theming#grouped-component-blocks)

**`function`** — A named, reusable block of logic that can be called from actions and calculated values. [Docs](Advanced-Logic#functions)

**`fumble:`** — Parameter on `roll(...)` that sets the threshold for a fumble flag. The roll result gains `.fumble = true`. [Docs](Recipes#attack-with-critical-hits)

---

## G

**`globalStyles =`** — Config option pointing to a `.scss` file scoped to the entire system (sheets, chat cards, dialogs). [Docs](Theming#sidecar-stylesheets)

**`gmEdit`** — Visibility shorthand. GMs can edit; owners and viewers can only read. [Docs](Fields#visibility-tags)

**`gmOnly`** — Visibility shorthand. Only GMs can see or interact with this field. [Docs](Fields#visibility-shorthand-prefixes)

---

## H

**`has`** — Contains operator. `self.Tags has "magic"` checks if a collection includes a value. [Docs](Logic-Reference#comparison-operators)

**`health`** — Modifier on `resource` that marks it as the primary health pool (red/green bar, token bar 1, damage applicator target). [Docs](Fields#resource)

**`heading { }`** — A theme block that sets the color, font, size, and CSS transform for card titles and the document name. [Docs](Theming#grouped-component-blocks)

**`hidden`** — Visibility shorthand. The field is never rendered on the sheet but is still stored. [Docs](Fields#visibility-shorthand-prefixes)

**`hideLabel:`** — Parameter that hides a field's label (and notch) from the sheet. [Docs](Fields#standard-parameters)

**`hint:`** — Parameter on settings. Shows descriptive text under the setting name in the settings menu. [Docs](Config#settings)

**`html`** — A rich-text, multi-line formatted text field. Renders twice as wide as other fields. [Docs](Fields#html)

---

## I

**`icon:`** — Standard parameter on any field or action. Sets a Font Awesome icon. [Docs](Fields#standard-parameters)

**`image`** — A click-to-edit image field. Add `primary: true` to bind it to the document's portrait. [Docs](Fields#image)

**`imageAction:`** — Parameter on `table` that makes each row's image clickable, running the named action on that item. [Docs](Fields#item-list)

**`initial:`** — Parameter on number-based fields. Sets the starting value at document creation. Can be a static literal or a computed expression (applied once). [Docs](Fields#standard-parameters)

**`inventory`** — A visual grid-based inventory field with drag-and-drop. [Docs](Fields#inventory-field)

**`item`** — A document type for things characters own (spells, equipment, features…). [Docs](Document)

---

## K

**`keywords`** — A block inside `config` for defining reusable game mechanic terms that auto-generate player journals. [Docs](Keywords-and-Journals#keywords-system)

---

## L

**`label:`** — Standard parameter on any field. Overrides the English display label without changing the field ID. [Docs](Fields#standard-parameters)

**`limit:`** — Parameter on `prompt(...)`. Sets a time limit for the user to respond before the prompt times out. [Docs](Interactivity#interactive-prompts)

**`log()`** — Development helper that writes to the browser console. [Docs](Interactivity#debug-and-development-tools)

**`locked`** — Visibility shorthand. The field is visible and read-only for everyone; Active Effects cannot edit it. [Docs](Fields#visibility-tags)

---

## M

**`macro action`** — Modifier on `action` that makes it eligible to be dragged to the Foundry macro hotbar. [Docs](Interactivity#action-visibility-and-control)

**`macro`** — A field type that stores an executable Foundry macro. [Docs](Fields#macro-field)

**`Math.abs()` / `Math.ceil()` / `Math.floor()` / `Math.max()` / `Math.min()` / `Math.round()`** — Built-in math functions available in all logic. [Docs](Basic-Logic#common-math-functions)

**`max:`** — Parameter on number-based fields. Sets the maximum allowed value. Can be a computed expression. [Docs](Fields#standard-parameters)

**`measuredTemplate`** — A field that stores Foundry measured template data for area-of-effect placement. [Docs](Fields#measured-template)

**`min:`** — Parameter on number-based fields. Sets the minimum allowed value. [Docs](Fields#standard-parameters)

**`mod:`** — Parameter on `attribute` fields. A method block that derives the modifier from the raw score. If omitted, the score *is* the modifier. [Docs](Fields#attribute)

**`money`** — A currency field with single or multi-denomination support, calculator, and automatic conversion. [Docs](Fields#money)

---

## N

**`number`** — A basic numeric field with optional min, max, initial, value, and calculator support. [Docs](Fields#number)

---

## O

**`on`** — Declares a hook handler that runs automatically when a game event fires (e.g. `on turnStart { ... }`). [Docs](Interactivity#event-handling-hook-handlers)

**`or`** — Logical OR operator. Either condition can be true. [Docs](Basic-Logic#comparisons-and-conditions)

---

## P

**`page`** — A layout block that adds a new tab to the sheet. `page <Name> { ... }`. [Docs](Document#page)

**`paperdoll`** — A visual equipment-slot overlay on a character image. [Docs](Fields#paper-doll)

**`parent`** — Inside an item action, refers to the owning actor. Requires a `if (parent is SomeActor)` type guard. [Docs](Basic-Logic#accessing-character-data)

**`parent<type>`** — A picker field that lets users choose one of the parent actor's typed fields. [Docs](Fields#parent-property-reference)

**`pinned`** — A display field showing all items the user has pinned, with their actions. [Docs](Fields#pinned-field)

**`play`** — Visibility shorthand. The field or action is only visible in Play Mode. [Docs](Fields#visibility-shorthand-prefixes)

**`play()`** — Plays a sound file. `play(file: "sounds/hit.wav", volume: 75)`. [Docs](Interactivity#audio-integration)

**`primary:`** — Parameter on `image` fields. `primary: true` binds the field to the document's native portrait/token image. [Docs](Fields#image)

**`prompt()`** — Opens an input dialog to collect user input mid-action. [Docs](Interactivity#interactive-prompts)

---

## R

**`readonly`** — Visibility shorthand. The field is visible to all but never editable or clickable. [Docs](Fields#visibility-tags)

**`resistances`** — A display field that shows a summary table of damage-type resistances from Active Effects. [Docs](Fields#resistances)

**`resource`** — A field with `current`, `temp`, and `max` sub-fields. Renders as an animated bar. Mark with `health` or `wounds` for special treatment. [Docs](Fields#resource)

**`returns`** — Part of function syntax: `function Name(...) returns number { ... }`. Declares what type the function returns. [Docs](Advanced-Logic#functions)

**`roll()`** — The dice-rolling function. Accepts Foundry dice expressions with optional ISDL field references. Returns a roll object. [Docs](Basic-Logic#dice-rolling)

**`rollVisualizer`** — A display field that charts the probability distribution, average, and min/max of a dice formula. [Docs](Fields#roll-visualizer)

**`row`** — A layout block that places its children side by side horizontally. [Docs](Document#row)

---

## S

**`secret`** — Visibility shorthand. Hidden from non-owner viewers; visible to GMs and owners. [Docs](Fields#visibility-shorthand-prefixes)

**`section`** — A layout block that groups related fields in a labeled card on the sheet. [Docs](Document#section)

**`self`** — Inside any action or function, refers to the document the action is attached to. [Docs](Basic-Logic#accessing-character-data)

**`self<type>`** — A picker field that lets users choose one of the same document's typed fields at play time. [Docs](Fields#self-property-reference)

**`self.update()`** — Forces pending document changes to apply immediately within the current action. [Docs](Interactivity#debug-and-development-tools)

**`settings`** — A block inside `config` for declaring Foundry game settings (`world` or `client` scope). [Docs](Config#settings)

**`sheetStyles =`** — Config option pointing to a `.scss` file scoped to the generated character sheets only. [Docs](Theming#sidecar-stylesheets)

**`status`** — Declares a status-effect icon that can be manually or automatically applied to an actor. [Docs](Keywords-and-Journals#status-effects)

**`string`** — A single-line text field. Can be restricted to a list of choices for a plain dropdown. [Docs](Fields#string)

**`style:`** — Parameter on `tracker` fields. Controls the visual presentation: `bar`, `segmented`, `icons`, `slashes`, `dial`, `clock`, or `plain`. [Docs](Fields#tracker)

**`System.<Name>`** — Read or write a declared game setting from logic. [Docs](Config#settings)

---

## T

**`table`** — A layout element for item lists (`table<ItemType> <Name>`) or custom data tables. [Docs](Fields#item-list)

**`tag`** — Line inside `chat { }` that renders a small chip at the bottom of the card. [Docs](Basic-Logic#chat-cards)

**`target`** — Inside an action, refers to the currently targeted Foundry token. Guard with `if (target is SomeType)`. [Docs](Basic-Logic#accessing-character-data)

**`theme { }`** — Block inside `config` for system-wide style tokens (colors, fonts, borders). Also usable as `theme:` on individual fields. [Docs](Theming)

**`time`** — A field that stores a real-world time value. [Docs](Fields#date-time-and-datetime)

**`tracker`** — A slimmed-down resource field with multiple visual styles (bar, segmented, clock…). [Docs](Fields#tracker)

---

## U

**`unlocked`** — Visibility shorthand. The field is always read/write for everyone with read access. [Docs](Fields#visibility-shorthand-prefixes)

**`User.isGM`** — Boolean expression that is true when the person clicking is a Gamemaster. [Docs](Basic-Logic#accessing-character-data)

**`User.name`** — String expression with the current user's display name. [Docs](Basic-Logic#accessing-character-data)

**`userColors =`** — Config option. Set `false` to disable per-document color pickers and lock the system theme. [Docs](Theming#per-document-color-pickers)

---

## V

**`value:`** — Parameter on most field types. When set, the field always equals this result (static or computed). Makes the field read-only. [Docs](Fields#standard-parameters)

**`visibility:`** — Parameter on any field or action. Accepts a `Visibility.X` constant or a method block returning one, for conditional show/hide/lock logic. [Docs](Fields#standard-parameters)

**`Visibility.default`** — Show for all; edit in Edit Mode only. The assumed value when nothing is returned. [Docs](Fields#visibility-tags)

**`Visibility.edit`** — Visible and editable only in Edit Mode. [Docs](Fields#visibility-tags)

**`Visibility.gmOnly`** — Only visible to GMs. [Docs](Fields#visibility-tags)

**`Visibility.hidden`** — Not rendered on the sheet at all. [Docs](Fields#visibility-tags)

**`Visibility.locked`** — Read-only for everyone; Active Effects cannot edit. [Docs](Fields#visibility-tags)

**`Visibility.play`** — Visible and usable only in Play Mode. [Docs](Fields#visibility-tags)

**`Visibility.readonly`** — Visible to all; never clickable or editable. [Docs](Fields#visibility-tags)

**`Visibility.secret`** — Hidden from non-owner viewers. [Docs](Fields#visibility-tags)

**`Visibility.unlocked`** — Always read/write for everyone with read access. [Docs](Fields#visibility-tags)

---

## W

**`wait`** — Pauses an action for a given duration. `wait 3 seconds`. [Docs](Interactivity#timing-and-delays)

**`when:`** — Parameter on `status` declarations. A condition expression that auto-applies the status when true. [Docs](Keywords-and-Journals#status-effects)

**`where:`** — Filter expression on table, inventory, and document-choice fields. `item` is the alias for each element being tested. [Docs](Fields#item-list)

**`wide`** — Line inside `chat { }` that renders the expression full-width. [Docs](Basic-Logic#chat-cards)

**`width { }` / `height { }`** — Theme blocks for constraining a field's or container's dimensions. Field-only tokens (not valid in global `config { theme }`). [Docs](Theming#grouped-component-blocks)

**`wounds`** — Modifier on `resource` that marks it as a wounds-style pool (empty = fine, full = in trouble) with a blue/teal gradient. [Docs](Fields#resource)

---

## Z

**`zoom:`** — Parameter on `actor`/`item` declarations. Scales the sheet contents by a percentage. [Docs](Document#document-parameters)
