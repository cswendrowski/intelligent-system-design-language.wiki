# How Do I…?

Can't find the feature you need? This page maps plain-English goals to the exact doc section that answers them. Pick the closest description of what you're trying to do and follow the link.

> **Tip:** If a goal isn't listed here, try the [Glossary](Glossary) for individual keyword definitions, or browse [Recipes](Recipes) for copy-paste patterns.

---

## Fields & Data

| I want to… | Go here |
|---|---|
| Add a basic number (level, XP, gold) | [Fields — Number](Fields#number) |
| Add a yes/no checkbox | [Fields — Boolean](Fields#boolean) |
| Add a text field | [Fields — String](Fields#string) |
| Add a dropdown with fixed choices | [Fields — Choice String](Fields#choice-string) |
| Add a multi-select picker ("pick 2 of these traits") | [Fields — Choices String](Fields#choices-string-multi-select) |
| Add a rich-text / formatted description | [Fields — HTML](Fields#html) |
| Add a portrait / character image | [Fields — Image](Fields#image) |
| Move the portrait anywhere on the sheet | [Fields — Image](Fields#image) (`primary: true`) |
| Store a die size (d4, d6, d8…) | [Fields — Die Field](Fields#die-field) |
| Store a dice pool (2d6, 3d8…) | [Fields — Dice Field](Fields#dice-field) |
| Store date, time, or date-and-time | [Fields — Date, Time, and DateTime](Fields#date-time-and-datetime) |
| Add a health/mana bar with a token resource bar | [Fields — Resource](Fields#resource) |
| Add a score/modifier pair (like D&D STR 16 / +3) | [Fields — Attribute](Fields#attribute) |
| Add a tracker (mana, shields, clocks, stress) | [Fields — Tracker](Fields#tracker) |
| Add a World of Darkness–style damage track | [Fields — Damage Track](Fields#damage-track) |
| Add a currency system (gold/silver/copper) | [Fields — Money](Fields#money) |
| Add a measured template field for AoE spells | [Fields — Measured Template](Fields#measured-template) |
| Add an equipment paperdoll / slot layout | [Fields — Paper Doll](Fields#paper-doll) |
| Add a grid-based inventory | [Fields — Inventory Field](Fields#inventory-field) |
| Add a table of owned items (spells, equipment…) | [Fields — Item List](Fields#item-list) |
| Filter a table to show only some items (e.g. only Armor) | [Fields — Item List](Fields#item-list) (`where:`) |
| Let users pin frequently used items for quick access | [Fields — Pinned Field](Fields#pinned-field) |
| Add a custom data table | [Fields — Table Field](Fields#table-field) |
| Link to a single item via drag-and-drop | [Fields — Single Item](Fields#single-item) |
| Link to a single item via searchable dropdown | [Fields — Document Choice](Fields#document-choice) |
| Link to multiple items via dropdown | [Fields — Document Choices](Fields#document-choices) |
| Let the player pick which stat to roll at play time | [Fields — Self Property Reference](Fields#self-property-reference) |
| Let an item reference its owning actor's stats | [Fields — Parent Property Reference](Fields#parent-property-reference) |
| Show damage bonus / resistance summary tables | [Fields — Bonuses](Fields#bonuses) / [Resistances](Fields#resistances) |
| Show a probability chart for a dice formula | [Fields — Roll Visualizer](Fields#roll-visualizer) |
| Store an executable macro on a sheet | [Fields — Macro Field](Fields#macro-field) |
| Compute a field's value from other fields | [Fields — Number](Fields#number) (`value:`) |
| Set a field's starting value at character creation | [Fields — Number](Fields#number) (`initial:`) |
| Set a min or max on a number field | [Fields — Standard Parameters](Fields#standard-parameters) |
| Make a field always read-only | [Fields — Visibility Tags](Fields#visibility-tags) (`locked` / `readonly`) |
| Make a field completely invisible (but still store data) | [Fields — Visibility Shorthand Prefixes](Fields#visibility-shorthand-prefixes) (`hidden`) |
| Make a field only show in Edit Mode | [Fields — Visibility Shorthand Prefixes](Fields#visibility-shorthand-prefixes) (`edit`) |
| Make a field only show in Play Mode | [Fields — Visibility Shorthand Prefixes](Fields#visibility-shorthand-prefixes) (`play`) |
| Hide a field from players but show it to the GM | [Fields — Visibility Shorthand Prefixes](Fields#visibility-shorthand-prefixes) (`gmOnly`) |
| Hide a field from non-owner viewers | [Fields — Visibility Shorthand Prefixes](Fields#visibility-shorthand-prefixes) (`secret`) |
| Show a field only for a specific class or condition | [Fields — Standard Parameters](Fields#standard-parameters) (`visibility:`) |
| Hide a field unless in Edit Mode | [Fields — Visibility Shorthand Prefixes](Fields#visibility-shorthand-prefixes) (`edit`) |
| Keep a field always editable (skip Edit Mode requirement) | [Fields — Visibility Shorthand Prefixes](Fields#visibility-shorthand-prefixes) (`unlocked`) |
| Change a field's display label without changing its ID | [Fields — Standard Parameters](Fields#standard-parameters) (`label:`) |
| Add a Font Awesome icon to a field | [Fields — Standard Parameters](Fields#standard-parameters) (`icon:`) |
| Remove the calculator button on a number field | [Fields — Number](Fields#number) (`calculator: false`) |
| Make a number field show the calculator button | [Fields — Number](Fields#number) (`calculator: true`) |

---

## Layout & Styling

| I want to… | Go here |
|---|---|
| Place fields side by side | [Document — Row](Document#row) |
| Create a two-column layout | [Document — Column](Document#column) |
| Group related fields in a card/section | [Document — Section](Document#section) |
| Add a new tab to the character sheet | [Document — Page](Document#page) |
| Change the background pattern on a tab | [Document — Page](Document#page) (`background:`) |
| Change the system's primary color / fonts | [Theming](Theming) |
| Change the color for just one field | [Theming — Per-field overrides](Theming#per-field-overrides) |
| Set a field's min/max width or height | [Theming — Per-field overrides](Theming#per-field-overrides) (`width:`, `height:`) |
| Remove / change the border on a section | [Theming — Theming layout containers](Theming#theming-layout-containers) |
| Remove the box shadow (elevation) on a section | [Theming — Theming layout containers](Theming#theming-layout-containers) |
| Change colors, fonts or borders at the system level | [Theming](Theming) |
| Add a web font or film-grain texture | [Theming — Sidecar stylesheets](Theming#sidecar-stylesheets) |
| Style chat cards, dialogs, or non-sheet surfaces | [Theming — Sidecar stylesheets](Theming#sidecar-stylesheets) (`globalStyles`) |
| Write custom CSS that survives regeneration | [Custom Code & Styles](Custom-Code) |
| Use CSS classes to target specific fields | [Theming — Per-field overrides](Theming#per-field-overrides) (`.isdl-field-<name>`) |
| Lock down the system look (no per-player color pickers) | [Theming — Per-document color pickers](Theming#per-document-color-pickers) (`userColors = false`) |
| Make play-mode text more readable | [Theming — Readable play mode](Theming#readable-play-mode) |
| Set the default sheet size | [Document — Document Parameters](Document#document-parameters) (`width:`, `height:`) |
| Scale the entire sheet up or down | [Document — Document Parameters](Document#document-parameters) (`zoom:`) |

---

## Rolls & Dice

| I want to… | Go here |
|---|---|
| Roll dice in an action | [Basic Logic — Dice Rolling](Basic-Logic#dice-rolling) |
| Add a roll button directly on an attribute | [Fields — Attribute](Fields#attribute) (`roll:`) |
| Run a function when an attribute is clicked | [Fields — Attribute](Fields#attribute) (`function:`) |
| Use Foundry dice modifiers (keep highest, explode…) | [Basic Logic — Common Dice Patterns](Basic-Logic#common-dice-patterns) |
| Roll with advantage (2d20 keep highest) | [Recipes — Rolling with Advantage / Bonuses](Recipes#rolling-with-advantage--bonuses) |
| Detect a critical hit or fumble | [Recipes — Attack with Critical Hits](Recipes#attack-with-critical-hits) |
| Count successes in a dice pool | [Recipes — Dice Pool: Counting Successes](Recipes#dice-pool-counting-successes) |
| Check if any die in a pool shows a 1 | [Recipes — Dice Pool: Fail if Any Die Shows a 1 (EZD6)](Recipes#dice-pool-fail-if-any-die-shows-a-1-ezd6) |
| See the expected value / distribution of a formula | [Fields — Roll Visualizer](Fields#roll-visualizer) |
| Display a roll with a full breakdown in chat | [Basic Logic — Roll Properties](Basic-Logic#roll-properties) |
| Add a flat bonus to a roll from a prompt | [Recipes — Rolling with Advantage / Bonuses](Recipes#rolling-with-advantage--bonuses) |
| Make a damage roll with a typed damage type | [Fields — Choice DamageType](Fields#choice-damagetype-wip) |
| Step a die up or down (d6 → d8) | [Fields — Die Field](Fields#die-field) |

---

## Logic & Calculations

| I want to… | Go here |
|---|---|
| Compute a value from other fields | [Fields — Standard Parameters](Fields#standard-parameters) (`value:`) |
| Compute a resource's max from other fields | [Fields — Resource](Fields#resource) (`max:`) |
| Write an `if/else` condition | [Basic Logic — Comparisons and Conditions](Basic-Logic#comparisons-and-conditions) |
| Use a ternary shorthand (condition ? A : B) | [Basic Logic — Shorthand Conditions](Basic-Logic#shorthand-conditions-ternary-operator) |
| Store a temporary value during an action | [Basic Logic — Variables](Basic-Logic#variables) (`fleeting`) |
| Store an immutable constant | [Basic Logic — Variables](Basic-Logic#variables) (`eternal`) |
| Use `Math.floor`, `Math.max`, etc. | [Basic Logic — Common Math Functions](Basic-Logic#common-math-functions) |
| Reuse logic across multiple actions | [Advanced Logic — Functions](Advanced-Logic#functions) |
| Call a function from a calculated `value:` field | [Advanced Logic — Functions in Calculated Values](Advanced-Logic#functions-in-calculated-values) |
| Loop over all items in a table | [Advanced Logic — Each Loops](Advanced-Logic#each-loops) |
| Loop over a numeric range | [Advanced Logic — Number Range Iteration](Advanced-Logic#number-range-iteration) |
| Check if a field exists before using it | [Advanced Logic — Logical Operators](Advanced-Logic#logical-operators) (`exists`) |
| Access the character's own fields | [Basic Logic — Accessing Character Data](Basic-Logic#accessing-character-data) (`self`) |
| Access the owning actor from an item action | [Basic Logic — Accessing Character Data](Basic-Logic#accessing-character-data) (`parent`) |
| Access the currently targeted token | [Basic Logic — Accessing Character Data](Basic-Logic#accessing-character-data) (`target`) |
| Check if the current user is a GM | [Basic Logic — Accessing Character Data](Basic-Logic#accessing-character-data) (`User.isGM`) |
| Read or write a game setting from logic | [Config — Settings](Config#settings) |
| Force a document update mid-action | [Interactivity — Debug and Development Tools](Interactivity#debug-and-development-tools) (`self.update()`) |
| Add a log statement for debugging | [Interactivity — Debug and Development Tools](Interactivity#debug-and-development-tools) |
| Use a JavaScript escape hatch for unsupported operations | [Logic Reference — JavaScript Escape Hatch](Logic-Reference#javascript-escape-hatch) |
| Write native Foundry JS that survives regeneration | [Custom Code & Styles](Custom-Code) |

---

## Items & Tables

| I want to… | Go here |
|---|---|
| Add a list of owned items (equipment, spells) | [Fields — Item List](Fields#item-list) |
| Filter the table to only show certain items | [Fields — Item List](Fields#item-list) (`where:`) |
| Click an item's image to run an action | [Fields — Item List](Fields#item-list) (`imageAction:`) |
| Add a custom data table with flexible columns | [Fields — Table Field](Fields#table-field) |
| Choose which columns show by default | [Fields — Table Field](Fields#table-field) (`fields:`) |
| Aggregate item weights / values with a progress bar | [Fields — Inventory Field](Fields#inventory-field) (`sum:`, `sumMax:`) |
| Let the player link one item via drag-and-drop | [Fields — Single Item](Fields#single-item) |
| Let the player pick an item from a dropdown | [Fields — Document Choice](Fields#document-choice) |
| Let the player pick multiple items from a dropdown | [Fields — Document Choices](Fields#document-choices) |
| Loop over all items in a table in action code | [Advanced Logic — Each Loops](Advanced-Logic#each-loops) |
| Compute a total from owned item values (weight, bonuses) | [Recipes — Advanced Inventory Weight System](Recipes#advanced-inventory-weight-system) |
| Track item uses / charges | [Recipes — Tracking Uses Left](Recipes#tracking-uses-left) |

---

## Interactivity & Chat

| I want to… | Go here |
|---|---|
| Add a button that does something | [Basic Logic — Simple Actions](Basic-Logic#simple-actions) |
| Post a message to the chat log | [Basic Logic — Chat Cards](Basic-Logic#chat-cards) |
| Show a roll with an expandable breakdown in chat | [Basic Logic — Roll Properties](Basic-Logic#roll-properties) |
| Add flavor text at the top of a chat card | [Basic Logic — Chat Cards](Basic-Logic#chat-cards) (`flavor`) |
| Add small chips / tags at the bottom of a chat card | [Basic Logic — Chat Cards](Basic-Logic#chat-cards) (`tag`) |
| Ask the player a question mid-action | [Interactivity — Interactive Prompts](Interactivity#interactive-prompts) |
| Ask the GM for approval mid-action | [Interactivity — Interactive Prompts](Interactivity#interactive-prompts) (`target: "gm"`) |
| Give an action a timeout if no answer arrives | [Interactivity — Interactive Prompts](Interactivity#interactive-prompts) (`limit:`) |
| Disable an action button when it can't be used | [Interactivity — Action Visibility and Control](Interactivity#action-visibility-and-control) (`Visibility.locked`) |
| Hide an action from players | [Interactivity — Action Visibility and Control](Interactivity#action-visibility-and-control) |
| Make an action available on the Foundry macro hotbar | [Interactivity — Action Visibility and Control](Interactivity#action-visibility-and-control) (`macro action`) |
| React to turn start / turn end in combat | [Interactivity — Event Handling](Interactivity#event-handling-hook-handlers) (`on turnStart`, `on turnEnd`) |
| React to damage being applied | [Interactivity — Event Handling](Interactivity#event-handling-hook-handlers) (`on preApplyDamage`) |
| React to character death | [Interactivity — Event Handling](Interactivity#event-handling-hook-handlers) (`on death`) |
| Intercept and modify incoming damage | [Recipes — Handling shields / armor / resistances / etc](Recipes#handling-shields--armor--resistances--etc) |
| Play a sound when an action runs | [Interactivity — Audio Integration](Interactivity#audio-integration) |
| Add a delay / countdown between steps | [Interactivity — Timing and Delays](Interactivity#timing-and-delays) |
| Listen to a Foundry hook | [Interactivity — Event Handling](Interactivity#event-handling-hook-handlers) |
| Advance combat to the next turn | [Interactivity — System Integration](Interactivity#system-integration) (`Combat.nextTurn()`) |
| Show an action only on the actor's turn | [Recipes — Tracking actions and ending turn automatically](Recipes#tracking-actions-and-ending-turn-automatically) |

---

## Status Effects & Keywords

| I want to… | Go here |
|---|---|
| Add a status condition icon (Poisoned, Stunned…) | [Keywords & Journals — Status Effects](Keywords-and-Journals#status-effects) |
| Auto-apply a status when a condition is true | [Keywords & Journals — Status Effects](Keywords-and-Journals#status-effects) (`when:`) |
| Mark an actor as dead when HP reaches 0 | [Keywords & Journals — Status Effects](Keywords-and-Journals#status-effects) (`death status`) |
| Define game terms with colored badges in journals | [Keywords & Journals — Keywords System](Keywords-and-Journals#keywords-system) |
| Auto-generate player-facing journals for keywords | [Keywords & Journals — Automatic Journal Generation](Keywords-and-Journals#automatic-journal-generation) |
| Show/hide fields based on which class the character picked | [Recipes — Class adds fields](Recipes#class-adds-fields-rage-bloodlust-etc) |
| Apply a timed condition (stunned for 2 rounds) | [Recipes — Status Effects and Conditions](Recipes#status-effects-and-conditions) |
| Reduce/negate damage with resistances | [Recipes — Handling shields / armor / resistances / etc](Recipes#handling-shields--armor--resistances--etc) |

---

## Project & Publishing

| I want to… | Go here |
|---|---|
| Set the system ID, name, and description | [Config](Config) |
| Declare game settings (world or per-user) | [Config — Settings](Config#settings) |
| Publish my system to GitHub | [GitHub Integration](GitHub-Integration) |
| Define actor types (PC, NPC, Monster…) | [Document](Document) |
| Define item types (Spell, Equipment, Feature…) | [Document](Document) |
| Use the `import` keyword / split into multiple files | [Config](Config) — multi-file import is not yet available in the current release |
| Write custom Foundry JS that survives regeneration | [Custom Code & Styles](Custom-Code) |
| Write custom CSS that survives regeneration | [Custom Code & Styles](Custom-Code) |
| Build from the command line (CI/CD) | [Command Line Interface](Command-Line-Interface) |
| Troubleshoot generation errors | [Troubleshooting](Troubleshooting) |
