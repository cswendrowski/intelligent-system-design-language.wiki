Defines a Document type, which will generate out datamodels, a sheet, and other wiring.

Available Types: `actor`, `item`

**Syntax:** `actor <ID> { <CHILDREN> }`

**Syntax:** `item <ID> { <CHILDREN> }`

# Children

## Section
**Syntax:** `section <ID> { <DOCUMENT_CHILDREN> }`

 Allows you to nest related properties and actions together.

Example:
```js
section Resources {
    resource HP
    resource MP

    action Heal {
        self.HP += 10
    }
}
```

## Properties

There's a variety of property types and other children you can define on Documents.

Most properties support the following modifiers:
* `hidden` - Generates data models and preparation, but does not render on the sheet. Example: `hidden number TotalDeaths`
* `readonly` - Prevents the user from modifying this value. Example: `readonly number PassivePerception`

### Number
`number <ID>` - A basic number field, default of `0`.

### String
`string <ID>` - A basic string field, default of `""`

### Boolean
`boolean <ID>` - A basic boolean field, renders as a checkbox. Default of `false`

### Resource
`resource <ID>(max: <NUMBER or METHOD>)` - A fancier version of `number`, this generates both a `current` and `max` field and enforces `current` being <= `max`.

Example:
`resource Recharges(max: 6)`

A method can also be provided to calculate the max based on other attributes:
```
number Warrior
resource Fate(max: {
    return self.Warrior + 6
})
```

**Known Issue:** You can currently only reference properties in the same `section` / base level of the document.

This will fail:
```
section Attributes {
    number Warrior
}
resource Fate(max: {
    return self.Warrior + 6
})
```

### Attribute
`attribute <ID>(min: <INT>, max: <INT>, mod: <METHOD>)` - An input number is used to derive a more useful `mod` number that becomes the default value referenced. It can reference iself.

Example:
```
attribute Strength(min: 1, max: 30, mod: {
    return (self.Strength - 10) / 2
}
```


## Logic

### Action
`action <ID> { <METHOD> }` - Renders a button that executes the given action when clicked.

Example:
```
action LevelUp {
    self.Experience -= 10
    self.Level++
}
```

# Example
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