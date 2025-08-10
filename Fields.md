There's a variety of Field types and other children you can define on Documents.

## Standardized Fields

The docs below will reference "standardized" fields. A goal of ISDL is that you should't have to remember what fields do what for standard features. All non-deprecated fields now meet this goal.

### Standard Parameters

Standardized fields support the following parameters:

* The `icon` parameter, to set an Font Awesome icon
* The `color` parameter, which is used in replacement of the user's primary color choice
* The `label` parameter, which overrides the English localization for the label
* Visibility, via either a modifier on the field such as `gmOnly string Thing` or via the `visibility` param, which can return either a visibility or a method that calculates a visibility.
* Additionally, all number-based fields such as Number, Attribute, Resource, and Tracker support the following:
    * `min` - The minimum value
    * `initial` - The initial value at create time
    * `value` - If set, this will made the field "calculated", always resulting in this value. The user and AE's will be unable to edit it.
    * `max` - The maxium value
* String and Boolean also accept a `value` parameter

Visibility, when set via the parameter, can be calculated to allow for complex Visibility rules. For instance, you may want to only display a field if the user is a certain class.
```js
string HeroType(choices: ["Tank", "Mage", "Rogue"])
tracker Mana(visibility: {
    if (self.HeroType equals "Mage") return Visibility.default
    return Visibility.hidden
})
```
`Visiblity.default` will use the standard visibility rules - displayed for all, only editable in EditMode.
If nothing is returned, `Visibility.default` is the assumed value:
```js
string HeroType(choices: ["Tank", "Mage", "Rogue"])
tracker Mana(visibility: {
    if (self.HeroType !equals "Mage") return Visibility.hidden
    // Will assume Default visibility
})
```

Another common pattern is disabling an Action when it's not valid to be run:
```js
action Refill(icon: "fa-duotone fa-solid fa-sparkles", visibility: { 
    if (self.Mana == self.Mana.Max) return Visibility.locked 
    }) 
{
    self.Mana = self.Mana.Max
}
```

### Visibility Tags

Here's a handy chart about visibility & permissions.

| **Syntax**               	| **GM**                           	   | **Owner**                        	   | **Viewer**              	   | **Active Effects**         	|
|--------------------------	|--------------------------------------|--------------------------------------|-----------------------------|----------------------------	|
| unlocked                 	| ✅Always Read / Write             	   | ✅Always Read / Write             	   | 👁️Read                   	 | ✅Can edit                  	|
| *default* (no tag)                  	| 📝Read / Write based on edit mode 	  | 📝Read / Write based on edit mode 	  | 👁️Read                   	 | ✅Can edit                  	|
| secret                    	| 📝Read / Write based on edit mode 	  | 📝Read / Write based on edit mode 	  | ❌Can’t see              	   | ✅Can edit                  	|
| edit                     	| 📝Read / Write only in edit mode  	  | 📝Read / Write only in edit mode  	  | 👁️Read only in edit mode 	 | ✅Can edit                  	|
| play | 📝Read / Write only in play mode  	  | 📝Read / Write only in play mode  	  | 👁️Read only in play mode 	 | ✅Can edit                  	|
| gmEdit                    	| 📝Read / Write based on edit mode 	  | 👁️Read                            	 | 👁️Read                   	 | 🧙GM’s making AE’s can edit 	|
| gmOnly                    	| 📝Read / Write based on edit mode 	  | ❌Can’t see                       	   | ❌Can’t see              	   | 🧙GM’s making AE’s can edit 	|
| locked (also calculated) 	| 👁️Read                            	 | 👁️Read                            	 | 👁️Read                   	 | ❌Can not edit              	|
| hidden                   	| ❌Can’t see                       	   | ❌Can’t see                       	   | ❌Can’t see              	   | ✅Can edit                  	|


### Parameters

The shorthands are always true, but sometimes you want to conditionally make them true, such as hiding certain fields unless criteria are met:

```js
action Heal(hidden: !self.HasHealing) { . . . }
```

Standardized fields also allow the current `value` of the field to be calculated, making it implicitly `locked`

## Simple Fields

These fields map to standard Foundry schema fields, and with enough effort you could build a system using mostly these.

| **Field**     	| **Datatype** 	| **Summary**                   	                                                                                                                                                                                           | 
|---------------	|--------------	|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [boolean](#boolean)       	| Boolean      	| Use to store simple yes / no values, such as "Equipped" or "Has Magic". Useful for showing / hiding other fields.                                                                	                                        | 
| [number](#number)        	| Number       	| A basic number field that can be optionally bounded with a min / max, or calculated. Use for currency, amounts, total weight, experience, bonuses, etc.                          	                                        |
| [string](#string)        	| String       	| A basic unformatted single-line textfield. Use for summaries, triggers, or other simple info.                 	                                        | 
| [html](#html)          	| HTML         	| A multi-line formatted text block. Use for Effects, biographies, etc.                                                                                                            	                                        | 
| [date](#date-time-and-datetime)          	| String         	| Use to store a realworld date, such as "advancement granted" etc.                                                                                                            	                                            | 
| [time](#date-time-and-datetime)          	| String         	| Use to store a realworld time, such as "last used"  etc.                                                                                                            	                                                     | 
| [datetime](#date-time-and-datetime)          	| String         	| Use to store a realworld date & time, such as "advancement granted" etc.                                                                                                            	                                     |




## Common building blocks

To speed up building and enable certain Foundry features such as Resource bars, these fields wrap common TTRPG concepts and pairs them with ISDL built-in and native Foundry functionality.

| **Field**     	| **Datatype** 	| **Summary**              	| 
|---------------	|--------------	|----------------------------------------------------------------	|
| [resource](#resource)      	| Complex      	| A special number that wires up resource bars for Tokens and supports "Temporary" values that get removed first. Works with damage application. Use for Health, Mana, Armor, etc. 	| 
| [attribute](#attribute)     	| Complex      	| A special number that calculates a mod value. Use for attribute scores.            	| 
| [tracker](#tracker) | Complex | A slimmer version of Resources that support Temporary values and a variety of visual styles. Use for Mana, Shields, Gauges, etc.
| [die](#die-field)          	| String         	| Stores a single die value (d4, d6, d8, etc.) with die step operations. Use for damage dice, skill dice, etc.                                                                                                            	 |
| [dice](#dice-field)          	| Complex | Stores a number of dice and a size such as "2d6". Use for attack rolls, damage formulas, etc.                                                                                                            	                |



## Document Links / Embeds

It's common to want an Document to own or link to other Documents - usually Items, but sometimes other Actors as well. These fields set that up and allow you to "include" that other document's data in this one.

| **Field**     	| **Datatype** 	                   | **Summary**                                            	| 
|---------------	|----------------------------------|---------------------------------------------------------	|
| [Item Array](#item-list)    	| Embedded array of Item  	        | Stores a list of Items on this Actor. Use for owned Equipment, Spells, Features, etc.                                                                                            	| 
| [Document Link](#single-item) 	| UUID         	                   | Links to a single Document via drag & drop. Use for "chosen spell", "equipped helmet", etc.                                                                                                      	| 
| [Parent Reference](#parent-property-reference) | String         	                 | Allows a user to pick a field, such as a Resource or Attribute, on the Parent document. Use for Attack Mod setup, resource spent on use, etc.                                                                                                      	| 
| [Document Choice](#document-choice) 	| UUID         	                   | Links to a single Document via a searchable dropdown. Use for "chosen spell", "equipped helmet", etc.                                                                                                      	| 
| [Document Choices](#document-choice) 	| Array of UUID         	          | Links to multiple Documents via a searchable dropdown. Use for "chosen features", "equipped armor", etc.                                                                                                      	|
| [paperdoll](#paper-doll) 	| Object of UUID         	         | Links to multiple Documents via a set of boxes over an image. Use for "equipped armor" and "equipped weapons", etc.                                                                                                      	| 
| [Table](#table-field) | Embedded array of Item         	 | Creates a customizable data table for displaying structured information. More flexible than document arrays.                                                                                                      	|
| [macro](#macro-field) | UUID | Stores a Foundry macro that can be executed. Useful for complex actions or community module integration.                                                                                                      	| 
| [measuredTemplate](#measured-template) | Complex | Stores Foundry VTT measured template data for spells and abilities that create areas of effect. |

### Boolean
`boolean <ID>` - A basic boolean field, renders as a checkbox. Default of `false`

Example:
```js
boolean Slowed
boolean Dazed
````
<img width="412" height="161" alt="image" src="https://github.com/user-attachments/assets/890aa0b8-a223-4c35-8351-a616f82c13bb" />


### Number
`number <ID>` - A basic number field, default of `0`.

Example:
```js
number Level
```
<img width="392" height="67" alt="image" src="https://github.com/user-attachments/assets/b9eb5092-2fef-4266-8958-1b5bf9f2e99f" />

Number also supports several optional parameters. Use as many or as few as you would like!

* `icon` - Associates an icon with this property
* `color` - When paired with `icon`, draws the icon in that color.
* `min` - Sets the min value this number can be. Computable.
* `initial` - Sets the initial value this number will have on creation. Static values only, can't be computed.
* `value` - Can be set to either a static or computed value. This will result in the base value of this field always being this output, although Active Effects can still modify the base value. Setting `value` will make the property `readonly` for users. Useful for calculated amounts, such as Defense.
* `max` - Sets the max value this number can be. Computable.

Examples:
```js
number Level(min: 1, max: 10, initial: 5, icon: "fa-solid fa-chart-line", color: #FF7F50)
number Defense(value: {
  return self.Fight + self.Flight
})
```


### String
`string <ID>` - A basic string field, default of `""`. Rendered as a text input by default.

Example:
```js
string Summary
```
<img width="199" height="72" alt="image" src="https://github.com/user-attachments/assets/a82333a7-e714-4e53-bab1-9d3125583f1e" />

A string can also be restricted to a list of choices, which instead renders as a dropdown.

Example:
```js
string Type(choices: ["A", "B", "C"])
```
![image](https://github.com/user-attachments/assets/1ce8b16d-6045-4631-9123-e9bbc6802859)

#### Enhanced Choice Fields with Metadata

Choice fields support rich metadata including icons, colors, and labels for each option:

```js
string WeaponType(choices: [
    { value: "Sword", label: "Sword", icon: "fa-solid fa-sword", color: "#C0C0C0" },
    { value: "Bow", label: "Bow", icon: "fa-solid fa-bow-arrow", color: "#8B4513" },
    { value: "Staff", label: "Magic Staff", icon: "fa-solid fa-magic", color: "#9370DB" }
])
```

This creates a visually rich dropdown where each option displays with its custom icon and color, and can have a different display label than its stored value.

A string can additionally have a calculated value, which makes it readonly
```js
        string TestReadout(value: "Test")
        string ManaReadout(value: {
            return self.Mana + " Mana left"
        })
```

### HTML
`html <ID>` - A richtext formatting field capable of having content links, inline rolls, and text formatting. Renders twice as wide on a sheet as other Properties. Default of `""`

Example:
```js
html HtmlField
```
<img width="386" height="395" alt="image" src="https://github.com/user-attachments/assets/08aedc3d-dffd-4008-ad05-36c2a7f9f0cb" />

### Date, Time, and DateTime
These fields store real-world temporal information for tracking game events and scheduling.

**Date Field:**
`date <ID>` - Stores a date value for tracking when events occurred.

Example:
```js
date LastAdvancement
date CharacterCreated
```

**Time Field:**
`time <ID>` - Stores a time value for tracking specific times.

Example:
```js
time SessionStartTime
time LastUsed
```

**DateTime Field:**
`datetime <ID>` - Stores both date and time information.

Example:
```js
datetime LastLogin
datetime SpellCastTime
```

### Resource
`resource <ID>(max: <NUMBER or METHOD>)` - A fancier version of `number`, this generates a `current`, `temp`, and `max` field and enforces `current` being <= `max`. There is no `min` - negatives are allowed. Renders with an animated bar based on how full the resource is.

Example:
`resource ResourceField`

<img width="391" height="256" alt="image" src="https://github.com/user-attachments/assets/f442c520-1a36-4b36-8d79-f6c048ce97fa" />

A method can also be provided to calculate the max based on other attributes:
```js
number Warrior
resource Fate(max: {
    return self.Warrior + 6
})
```
![image](https://github.com/user-attachments/assets/4e02c68f-80b0-4398-b0da-c777d7deac8d)

When subtracting from the Resource, temp amounts are automatically removed first.
![isdl-temp](https://github.com/user-attachments/assets/eb98ed0a-6b85-4087-aece-0c5cff637560)

`color` Can be set to customize the coloring of the box:
```js
resource Fate(color: #FFF)
```

`health` or `wounds` marks this resource as the primary one for keeping track of health. This is restricted to one instance per document. Both will do the following:
1. The resource will use a custom red (low) to green (high) resource bar render
1. The resource will become the automatic bar1 resource on Tokens, unless token defaults are setup otherwise
1. Changes to this resource will cause dynamic token rings to flash
1. The resource is what will be modified by the Damage Applicator

```js
        health resource Health(max: {
            return self.Warrior + 6 + self.HealthMod
        })
```

### Attribute
`attribute <ID>(min: <NUMBER or METHOD>, max: <NUMBER or METHOD>, mod: <METHOD>)` - An input number is used to derive a more useful `mod` number that becomes the default value referenced. It can reference it's own base input number.

Example:
```js
attribute Strength(min: 1, max: 30, mod: {
    return (self.Strength - 10) / 2
}
```
![image](https://github.com/user-attachments/assets/9bf4975b-8458-4f3b-9b76-20b3de239d22)


### Pips
`pips <ID>(max: <NUMBER or METHOD>)` - Like a resource, this represents a number that can go up to a max. Unlike a Resource, this min is always 0, and visually this is presented as empty or filled in pips.

Pips have an option between two styles - circles and squares, with squares being the default.

Example:
```js
pips UsesLeft(max: {
    return self.LimitationAmount
}, style: circles)
```
![image](https://github.com/user-attachments/assets/a44ddddb-eaa9-4df9-ac96-c02cbc3d93b5)

Pips also support `initial`:
```js
pips UsesLeft(max: {
    return self.LimitationAmount
}, 
initial: {
    return self.LimitationAmount
}, 
style: circles)
```

### Single Item
`<ITEM NAME> <ID>` - Allows linking to an Item, be it on the same Actor or on another sheet / in the World / in a Compendium. This UX allows dragging an Item to the box to link it.

Example:
```js
Equipment Armor
```

![isdl-single-doc](https://github.com/user-attachments/assets/faa12244-9667-4b41-bc4d-631dcd65544f)


### Item List
`<ITEM NAME>[] <ID>` - A list of 0 or more Items of this Document Type that this Actor owns. Only available on Actor documents. This renders as a table with sort, search, and drag functionality on the sheet.

Example:
```js
actor PC {
    Equipment[] OwnedEquipment
}

item Equipment {
    string Type(choices: ["Armor", "Weapon"])
}
```

![image](https://github.com/user-attachments/assets/2e9a71c4-2a2c-45e6-b9e9-621e30423ff3)

The list of Items can be filtered on properties using the `where` parameter

Examples:
```js
        Equipment[] Armors(where: item.Type equals "Armor")
        Equipment[] Weapons(where: item.Type equals "Weapon")
```

### Tracker
`tracker <ID>(max: <NUMBER or METHOD>)` - A slimmed-down version of `resource` that supports temporary values and multiple visual styles. Perfect for secondary resources like mana, shields, or special abilities.

Example:
```js
number MagicSkill  
tracker Mana(max: {
    return self.MagicSkill * 2
}, style: segments, segments: 10)
```

**Supported styles:**
- `bar` (default) - Shows as a progress bar like resources
- `segments` - Shows as individual segments/boxes
- `circles` - Shows as filled/empty circles

**Parameters:**
- `max` - Maximum value (required)
- `style` - Visual style (bar, segments, circles)
- `segments` - Number of segments when using segments/circles style
- `initial` - Starting value on creation
- `color` - Custom color for the tracker

### Die Field
`die <ID>` - Stores a single die value (d4, d6, d8, d10, d12, d20, d100). Supports die step operations and renders with a die icon.

Example:
```js
die DamageDie(initial: "d6", choices: ["d4", "d6", "d8", "d10", "d12"])
```

**Smart Die Operations:**
Die fields support intelligent mathematical operations:
- `self.DamageDie += 1` - Steps up to the next die size (d6 → d8)
- `self.DamageDie -= 1` - Steps down to the previous die size (d8 → d6)  
- `self.DamageDie * 2` - Doubles the die size (d4 → d8, d6 → d12)
- `self.DamageDie / 2` - Halves the die size (d12 → d6, d8 → d4)

```js
action PowerUp {
    self.DamageDie += 1  // Upgrade from d6 to d8
    
    chat DieUpgrade {
        "Damage die increased to " + self.DamageDie + "!"
    }
}
```

**Parameters:**
- `initial` - Starting die size
- `choices` - List of allowed die sizes
- `value` - Calculated die value (makes field readonly)

### Dice Field  
`dice <ID>` - Stores a number of dice and a die size such as "2d6+3".

Example:
```js
dice AttackRoll(choices: ["d4", "d6", "d8", "d10", "d12"])
```

**Parameters:**
- `choices` - List of allowed die sizes

### Measured Template
`measuredTemplate <ID>` - Creates a field for storing Foundry VTT measured template data. Used for spells and abilities that create areas of effect.

Example:
```js
measuredTemplate BlastArea(icon: "fa-solid fa-explosion")
```

This field integrates with Foundry's template system and can store template type, distance, angle, and other properties.

### Macro Field
`macro <ID>` - Stores a Foundry macro that can be executed. Useful for complex actions or frequently used rolls.

Example:
```js
macro QuickHeal(label: "Quick Heal Spell")
```

Use with `self.MacroName.execute()` in actions to run the stored macro.

### Table Field
`table<DOCUMENT_TYPE> <ID>` - Creates a customizable data table for displaying structured information. Uses Vuetify DataTables with advanced features like sorting, filtering, and column management.

Example:
```js
table<Equipment> EquipmentTable(fields: ["Name", "Type", "Weight", "Value"])
table<Spell> SpellBook(where: self.Level >= spell.RequiredLevel)
```

**Features:**
- **Column Management** - Users can show/hide columns and reorder them
- **Advanced Filtering** - Built-in search and filter capabilities
- **Sorting** - Click column headers to sort data
- **Drag & Drop** - Items can be dragged to/from the table
- **Responsive Design** - Automatically adjusts to screen size

**Parameters:**
- `fields` - Array of field names to display as columns. If not specified, shows all fields
- `where` - Filter expression to limit which items appear in the table
- `icon` - Icon for the table section
- `label` - Custom label for the table

### Document Choice
`<DOCUMENT_TYPE> <ID>` - Allows selecting a single document from a searchable dropdown instead of drag-and-drop. Better UX for large collections.

Example:
```js
choice<Spell> ChosenSpell(global: true)  // Can select from world/compendiums
choice<Equipment> CurrentWeapon         // Limited to owned items
```

**Parameters:**
- `global` - If true, any Item in the World can be selected. If false, only items on the Document can be selected.

### Paper Doll
`paperdoll <ID>` - Creates an equipment interface overlaid on a character image. Perfect for visual equipment management.

Example:
```js
paperdoll Equipment(image: "path/to/character-outline.png", size: "medium")
```

**Parameters:**
- `image` - Path to the background character image
- `size` - Size of the paperdoll (small, medium, large)

### Parent Property Reference
`parentPropertyRef <ID>` - Allows referencing a field from the parent document (Actor). Useful in Items that need to reference the character's attributes.

Example:
```js
// In an Item document
parent<attribute> AttackAttribute(choices: ["Strength", "Dexterity", "Intelligence"])
```

This creates a dropdown of the parent Actor's attributes that can be selected and referenced in calculations.

### Damage Track (WIP)
`damageTrack <ID>` - Specialized field for tracking different types of damage separately from health. Supports multiple damage types and wound penalties.

Example:
```js
damageTrack Wounds(types: ["Bashing", "Lethal", "Aggravated"])
```

**Note:** This field is currently in development and may have limited functionality.