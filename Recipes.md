A collection of helpful snippets

# Rolling a standard D20 attack roll

Many D20 systems follow the form of d20 + Attribute mod for their attack. We can calculate the roll by storing per-equipment what Attribute it uses, then looking up the property on the parent (the Actor) and getting the mod.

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
  string Attribute(choices: [ "Strength", "Dexterity" ])
  html OnHit
  action Roll(icon: "fa-solid fa-dice-d20") {
        fleeting attack = roll(d20 + parent[self.CheckAttribute].mod)
        chat AttackRoll {
          attack
          self.OnHit
        }
  }
}
```

## Rolling with Advantage / Bonuses

Often players get granted boons / banes which modify the roll. We have future plans to allow asking for player or GM input (https://github.com/cswendrowski/intelligent-system-design-language/issues/52), but for now you can use one of these two options. These both rely on adding additional properties on the sheet to essentially build a "roller".

1) Have a default roll and swap it out as needed

This is a bit cleaner, but results in two sets of dice rolling.

```js
item Equipment {
  string Attribute(choices: [ "Strength", "Dexterity" ])
  html OnHit
  boolean HasAdvantage
  number AttackBonus(min: 0)
  action Roll(icon: "fa-solid fa-dice-d20") {
        fleeting attack = roll(d20 + parent[self.CheckAttribute].mod + self.AttackBonus)
        if (self.HasAdvantage) {
          attack = roll(d20kh + parent[self.CheckAttribute].mod + self.AttackBonus)
        }
        chat AttackRoll {
          attack
          self.OnHit
        }
  }
}
```

2) Swap out the entire chat

This will only result in one dice roll, but can quickly lead to a lot of duplicated code if you have complex requirements

```js
item Equipment {
  string Attribute(choices: [ "Strength", "Dexterity" ])
  html OnHit
  boolean HasAdvantage
  number AttackBonus(min: 0)
  action Roll(icon: "fa-solid fa-dice-d20") {
        if (self.HasAdvantage) {
          fleeting attack = roll(d20kh + parent[self.CheckAttribute].mod + self.AttackBonus)
          chat AttackRoll {
            attack
            self.OnHit
          }
        }
        else {
          fleeting attack = roll(d20 + parent[self.CheckAttribute].mod + self.AttackBonus)
          chat AttackRoll {
            attack
            self.OnHit
          }
        }
  }
}
```