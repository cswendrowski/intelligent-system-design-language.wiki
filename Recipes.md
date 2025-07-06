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

Many spells and talents can only be used so often, making it helpful to keep track of uses left automatically and block usage if no uses are left. `tracker` is a good element for this as it allows the max to be controlled by the user, or optionally a `max` can be set in the syntax. Trackers also have built-in UI to refill / empty them. `number` can also be used, although it doesn't allow a user editable max.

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

## Tracking actions and ending turn automatically

Many systems track Action Points (AP), and when you're out, your turn is up. Like skill uses, a `tracker` is a good element to use for this. This example takes advantage of `Combat.isMyTurn` to lock the Action to only be available when it's that character's turn

```js
actor PC {
  tracker AP(style: slashes, max: 3)
  
  on turnStart {
    self.AP = 3
  }

  Skill[] Skills
}

item Skill {
  tracker UsesLeft(style: slashes)
  number ApCost
  
  action Use(visibility: {
    if (self.UsesLeft <= 0) return Visibility.locked
    else if (Combat.isMyTurn) {
      return Visibility.default
    }
    else {
      return Visibility.locked
    }
  })
  {
    self.UsesLeft--
    // Do something
    if (parent is PC) {
      fleeting remainingAp = parent.AP - self.ApCost
      parent.AP = remainingAp
      if (remainingAp <= 0) {
        Combat.nextTurn()
      }
    }
  }
}
```

## Handling shields / armor / resistances / etc

A `health resource` already comes out of the box with support for temporary values, useful for things like basic shields or overflow health. Damage is applied to a sheet via a chat card driven UX.

For more advanced setups, you can use the `on preApplyDamage` to adjust the amount of damage about to be applied.

### Shields prevent all damage

```js
actor PC {
    tracker Shields(style: icons, icon: "fa-shield-halved")
    on preApplyDamage (damage) {
        if (self.Shields > 0) {
            self.Shields--
            damage = 0
            
            chat ShieldAbsorb {
                flavor "Shield Absorbed"
                "The shield absorbed the damage."
            }
        }
    }
}
```

### Armor is removed first
```js
actor PC {
    tracker Armor(style: slashes)
    on preApplyDamage (damage) {
        if (self.Armor > 0) {
            // Order is important
            fleeting remainingArmor = self.Armor - damage
            damage -= self.Armor
            self.Armor = remainingArmor 
        }
    }
}
```

### Damage resistance

ISDL doesn't currently support attaching damage types to damage, but for now you can do basic flat damage resistances

```js
actor PC {
    number DamageResistance(min: 0, max: 100) // 0 would resist no damage, 100 would resist all damage
    on preApplyDamage (damage) {
        damage *= 1 - (self.DamageResistance / 100)
    }
}
```

## Poison / Burn / etc

This example takes advantage of ISDL's custom Active Effect mode "Add Once". Hidden numbers aren't rendered on the sheet, but can be impacted by Active Effects. Setting up an effect with 3 current Burn AddOnce would add to the Burn when the Effect is added to the sheet.

```js
actor PC {
  hidden tracker BurnAmount
  on combatStart {
    self.BurnAmount = 0
  }

  on turnStart {
        if (self.BurnAmount > 0) {
            self.Health -= self.BurnAmount
            self.BurnAmount -= 1
            
            chat Burn {
                flavor "Hot hot hot"
                "You take " + self.BurnAmount + " 🔥 burn damage."
            }
        }
    }
}
```

### Item Weight

If your system cares about things like "how much can I carry", you can use a calculated value to help show that.

```js
actor PC {

  tracker WeightLimit(style: bar, min: 0, max: 100, value: {
    fleeting total = 0
    each loot in self.Loot {
        total += loot.Weight
    }
    return total
  })

  Loot[] Loot
}

item Loot {
  number Weight(min: 0)
}
```
