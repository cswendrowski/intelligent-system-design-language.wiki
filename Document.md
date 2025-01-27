Defines a Document type, which will generate out datamodels, a sheet, and other wiring.

Available Types: `actor`, `item`

**Syntax:** `actor <ID> { <CHILDREN> }`

**Syntax:** `item <ID> { <CHILDREN> }`

# Children

## Page
**Syntax:** `page <ID> { <DOCUMENT_CHILDREN> }`

Allows you to nest related sections, properties, and actions together on their own page. Nests visually on a sheet, but not in the datamodel. The pagename is rendered on the sheet as a tab. A default page of the name of the document type will always be created and house `description` and `effects`. Any top-level sections & properties will end up on this page as well.

Example:
```js

    page Alias {
        string SuperheroName
    }

    page Info(background: hideout) {
        string Type(choices: ["A", "B", "C"])
        string Summary
        
        html Background
        
        section Level {
            number Experience
            number Level(min: 1, max: 10)
            
            action LevelUp(disabled: self.Experience < 10) {
                self.Experience -= 10
                self.Level++
            }
        }
    }
    
    page Stats(icon: "fa-solid fa-chart-line", background: bricks) {
        section Attributes {
            attribute Fight(min: 1, max: 30, mod: {
                return (self.Fight - 10) / 2
            })
            attribute Flight(min: 1, max: 30, mod: {
                return (self.Flight - 10) / 2
            })
        }
        
        section StatusEffects {
            boolean Slowed
            boolean Dazed
        }
    }
    
    // Will show up on the base page
    section Health {
        resource HP(max: {
            return self.Endure + 6
        })
    }
}
```

![image](https://github.com/user-attachments/assets/657af041-3e75-49f6-a7f7-f501fa8d5044)

![image](https://github.com/user-attachments/assets/0c3d0988-4e4f-4d00-a194-3130a662a492)


As shown in the examples above, pages support both `icon` and `background` as options. The following backgrounds are available from https://heropatterns.com:

* topography (default)
* hideout
* graphpaper
* texture
* squares
* dominoes
* temple
* food
* anchors
* bubbles
* diamonds
* circuitboard
* bricks
* signal

## Section
**Syntax:** `section <ID> { <DOCUMENT_CHILDREN> }`

 Allows you to nest related properties and actions together. Nests visually on a sheet, but not in the datamodel. The section name is rendered on the sheet.

Example:
```js
section Level {
    number Experience
    number Level

    action LevelUp(disabled: self.Experience < 10) {
        self.Experience -= 10
        self.Level++
    }
}
```
![image](https://github.com/user-attachments/assets/da0dccbc-0111-45a2-9c56-1e05ff183c25)


## Properties

There's a variety of property types and other children you can define on Documents.

Most properties support the following shorthand modifiers:
* `hidden` - Generates data models and preparation, but does not render on the sheet. Example: `hidden number TotalDeaths`
* `readonly` - Prevents the user from modifying this value. Example: `readonly number PassivePerception`

They also support longform calculated results for these fields, useful when you want to conditionally hide things:

```js
action Heal(hidden: !self.HasHealing) { . . . }
```

### Boolean
`boolean <ID>` - A basic boolean field, renders as a checkbox. Default of `false`

Example:
```js
boolean Dazed
boolean Weakened
````
![image](https://github.com/user-attachments/assets/1768c6b9-e2ef-47a7-94c8-d564d647ef22)


### Number
`number <ID>` - A basic number field, default of `0`.

Example:
```js
number Experience
```
![image](https://github.com/user-attachments/assets/ad100fb8-c119-4acd-bf6e-f36763973b1d)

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
string Identity
```
![image](https://github.com/user-attachments/assets/5653de4d-38f2-4573-86f8-39e5a9c94788)

A string can also be restricted to a list of choices, which instead renders as a dropdown.

Example:
```js
string Type(choices: ["A", "B", "C"])
```
![image](https://github.com/user-attachments/assets/1ce8b16d-6045-4631-9123-e9bbc6802859)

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
html Background
```
![image](https://github.com/user-attachments/assets/fc8c95c8-b62f-479e-bf04-85efed553d5a)


### Resource
`resource <ID>(max: <NUMBER or METHOD>)` - A fancier version of `number`, this generates a `current`, `temp`, and `max` field and enforces `current` being <= `max`. There is no `min` - negatives are allowed. Renders with an animated bar based on how full the resource is.

Example:
`resource InventoryPoints(max: 6)`

![image](https://github.com/user-attachments/assets/8189b9ce-776f-438a-a9cb-f63d1d987faa)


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


## Logic

### Variables

#### Fleeting

Fleeting variables can change

Example:
```js
fleeting amount = 0
amount += self.STR
```

#### Eternal

Eternal variables never change

Example:
```js
eternal targetNumber = 5
if (self.STR < targetNumber) { . . . }
```

### Arrays

Variables support arrays:
```js
fleeting levelToBonus = [ 1, 2, 4, 6, 8 ]
```

### Math

The following math operations are supported:

* `+` - Addition, such as `5 + 5`
* `-` - Subtraction, such as `5 - 5`
* `*` - Multiplication, such as `5 * 5`
* `/` - Division, such as `5 / 5`
* `+=` - Shorthand for adding a value to the current variable, such as `amount += 5`
* `-=` - Shorthand for subtracting a value to the current variable, such as `amount -= 5`
* `++` - Shorthand for adding 1 to the current variable, such as `amount++`
* `--` - Shorthand for subtracting 1 to the current variable, such as `amount++`

### Comparisons

The following logical comparisons are supported:
* `<` - Less than
* `>` - Greater than
* `<=` - Less than or equal to
* `>=` - Greater than or equal to
* `==` - Equal to
* `equals` - Alternate form of Equal to
* `( <Expression> )` - Group an expression
* `-( <Expression> )` - Negate a grouped expression
* `if ( <Expression> ) { <BODY> }` - Boolean evaluation

Full if / else if / else syntax is supported

```js
if (self.Thing equals 5) { . . . }
else if (self.OtherThing <= 4) { . . . }
else if (self.IsThirdThing) { . . . }
else { . . . }
```

### Action
`action <ID> { <METHOD> }` - Renders a button that executes the given action when clicked.

Example:
```js
action LevelUp {
    self.Experience -= 10
    self.Level++
}
```

Actions support being conditionally disabled or hidden, helping to gate the logic:
```js
action LevelUp(disabled: self.Experience < 10) {
    self.Experience -= 10
    self.Level++
}
```
```js
action LevelUp(hidden: self.Experience < 10) {
    self.Experience -= 10
    self.Level++
}
```

Actions additionally support having an `icon` and `color` set:
```js
action Use(icon: "fa-solid fa-fire", color: #B22222) { . . . }
```

Within method blocks such as `action`, you can use the escape hatch `@js{ <JS HERE> }` to generate raw JS.

Example:
```js
action Use {
  @js{ const value = 5; }
  return self.STR + @js{ value }
}

### Roll
`<fleeting or eternal> <id> = roll(<formula>)` - Evaluates a roll and populates the variable with the result. Supports the full Foundry dice syntax.

Known Issue: If using Dice so Nice, this will cause the 3D die to roll when constructed.

Example:
```js
fleeting attack = roll(6d6 + 5)
```

Example:
```js
fleeting attack = roll(d20 + self.STR)
```

Example:
```js
fleeting attack = roll(d20 + parent[self.CheckAttribute].mod)
```

### Chat Card
`chat <ID> { <BODY> }` - Renders a Chat Card with the given parts. Rolls and HTML properties have special collapsible rendering.

The Body options are as follows:
* A fleeting or eternal variable
* A reference to a Property
* A literal number or string

Properties support the optional `tag` modifier, which renders them as a small box at the bottom of the chat card instead of the usual rendering.

Example:
```js
        fleeting attack = roll(d20 + parent[self.CheckAttribute].mod)

        chat AbilityRoll {
            "A wild attack is incoming!"
            attack
            tag self.Target
            tag self.Invoked
            tag self.Range
            tag self.CR
            self.BaseEffect
            self.DirectHit
            tag self.Limitation
        }
```
![image](https://github.com/user-attachments/assets/f6dd7cbc-5db9-40ec-a77b-2a3bdd4cdfe8)


# Full Example
```js
actor Hero {
    section Level {
        number Experience
        number Level

        action LevelUp(when: self.Experience >= 10) {
            self.Experience -= 10
            self.Level++
        }
    }

    section Attributes {
        number Dexterity
        number Insight
        number Might
        number Willpower
        attribute Strength(min: 1, max: 30, mod: {
            return (self.Strength - 10) / 2
        })
    }

    section Health {
        resource HP
        resource MP
        number Warrior
        resource Fate(max: {
            return self.Warrior + 6
        })
        readonly number Crisis
    }

    hidden number AvailableSkillLevels
}
```

### Each
`each <ID> in <COLLECTION ID> { <BODY> }` - Iterates over all the elements in the list / array

Example:
```js
        action Roll {
            fleeting levelToBonus = [ 1, 2, 4, 6, 8 ]
            fleeting itemBonus = 0
            
            each skill in self.Skills {
                itemBonus += skill.SkillMod
            }
            fleeting levelBonusRoll = roll(d6 + levelToBonus[1] + itemBonus)
            chat LevelBonus {
                levelBonusRoll
            }
        }
```