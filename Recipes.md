A collection of helpful snippets

# Rolling a standard D20 attack roll

Many D20 systems follow the form of d20 + Attribute mod for their attack. We can calculate the roll by storing per-equipment what Attribute it uses. Referencing this value will automatically get the parent's value and grab the mod by default for Attributes.

This example takes advantage of the powerful HTML editor to display rolls and other effects that occur on a hit, but more data modeling could be done to replace that with properties instead.

```js
actor PC {
  attribute Strength(min: 1, max: 30, mod: {
    return (self.Strength - 10) / 2
  }
  attribute Dexterity(min: 1, max: 30, mod: {
    return (self.Dexterity- 10) / 2
  }
  Equipment[] Equipment
}

item Equipment {
  parent<Attribute> Attribute
  html OnHit
  action Roll(icon: "fa-solid fa-dice-d20") {
        fleeting attack = roll(d20 + self.Attribute)
        chat AttackRoll {
          attack
          self.OnHit
        }
  }
}
```

## Rolling with Advantage / Bonuses

Often players get granted boons / banes which modify the roll. We can prompt either the current User (no `target`) 

```js
item Equipment {
  parent<Attribute> Attribute
  html OnHit
  action Roll(icon: "fa-solid fa-dice-d20") {
        fleeting attack = roll(d20 + self.Attribute)
        fleeting userAnswer = prompt {
          boolean HasAdvantage
          number Bonus
        }
        if (userAnswer.HasAdvantage) {
          attack = roll(2d20kh + self.Attribute + userAnswer.Bonus)
        }
        else {
          attack = roll(d20 + self.Attribute + userAnswer.Bonus)
        }
        chat AttackRoll {
          attack
          self.OnHit
        }
  }
}
```

or the GM (`target: GM`)

```js
item Equipment {
  parent<Attribute> Attribute
  html OnHit
  action Roll(icon: "fa-solid fa-dice-d20") {
        fleeting attack = roll(d20 + self.Attribute)
        fleeting gmAnswer = prompt(target: gm) {
          boolean HasAdvantage
          number Bonus
        }
        if (userAnswer.HasAdvantage) {
          attack = roll(2d20kh + self.Attribute + gmAnswer.Bonus)
        }
        else {
          attack = roll(d20 + self.Attribute + gmAnswer.Bonus)
        }
        chat AttackRoll {
          attack
          self.OnHit
        }
  }
}
```

## Detecting if an attack hits

Reading target data is available to non-GM's, and allows you to calculate if an attack should hit. `target` will resolve to the first target a user has, and if none are selected the code inside the target check won't run. Checking the document type of the target is a required step, as it helps to ensure safe access to the data - a `Monster` and a `Structure` might have very different data, for instance.

```js
actor NPC {
  number ArmorClass
}

item Equipment {
  parent<Attribute> Attribute
  html OnHit
  action Roll(icon: "fa-solid fa-dice-d20") {
        fleeting attack = roll(d20 + self.Attribute)
        if (target is NPC) {
          if (attack.total >= target.ArmorClass) {
            chat AttackRoll {
              attack
              self.OnHit
            }
          }
        }
        else { // Do something else }
  }
}
```

## Tracking Uses Left

Many spells and talents can only be used so often, making it helpful to keep track of uses left automatically and block usage if no uses are left. `tracker` is a good element for this as it allows the max to be controlled by the user, or optionally a `max` can be set in the syntax. `number` can also be used, although it doesn't allow a user editable max.

```js
item Skill {
  tracker UsesLeft(style: slashes)
  
  action Use(visibility: {
    if (self.UsesLeft <= 0) return Visibility.locked // Locked or readonly will disable the Action
    // If uses are left, the default visibility will be used
  })
  {
    self.UsesLeft--
    // Do something
  }
}
```

