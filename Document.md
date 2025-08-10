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

Documents, pages, and sections can all contain different types of content:

## Content Types

### Fields
Documents can contain various field types for data storage:
- **[Fields](Fields)** - Complete reference for all available field types

### Logic and Interactivity  
Add calculations, actions, and automation:
- **[Basic Logic](Basic-Logic)** - Variables, math, conditions, and simple actions
- **[Advanced Logic](Advanced-Logic)** - Functions, loops, and complex automation  
- **[Interactivity](Interactivity)** - User prompts, event handlers, and system integration

### Quick References
- **[Logic Reference](Logic-Reference)** - Complete syntax reference
- **[Recipes](Recipes)** - Copy-paste solutions for typical RPG mechanics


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
