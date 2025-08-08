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
actor Superhero {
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

<img width="1306" height="1031" alt="image" src="https://github.com/user-attachments/assets/54e97c5c-e836-447f-b9ed-75e7e0ab78b2" />

<img width="1306" height="1036" alt="image" src="https://github.com/user-attachments/assets/a3361cfb-3623-46b7-a2a9-a5007ba64d35" />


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
<img width="370" height="266" alt="image" src="https://github.com/user-attachments/assets/2eaed45e-b5a1-47ed-878c-29a1895cedf3" />

Documents, pages, and sections can all contain Fields:
[Fields](https://github.com/cswendrowski/intelligent-system-design-language/wiki/Fields)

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