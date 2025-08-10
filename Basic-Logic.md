# Basic Logic

Logic in ISDL lets you add calculations, conditions, and simple automation to your RPG systems. This page covers the fundamentals you'll need for most systems.

## Variables

Variables store temporary values during calculations and actions.

### Fleeting Variables

Fleeting variables can change their values - perfect for calculations and temporary storage:

```js
action CalculateBonus {
    fleeting baseAmount = 5
    fleeting levelBonus = self.Level * 2
    fleeting totalBonus = baseAmount + levelBonus
    
    self.AttackBonus = totalBonus
}
```

### Eternal Variables

Eternal variables never change - great for constants and configuration:

```js
action CheckDifficulty {
    eternal easyDC = 10
    eternal hardDC = 20
    
    fleeting roll = roll(d20) + self.Skill
    
    if (roll >= hardDC) {
        // Critical success!
    }
    else if (roll >= easyDC) {
        // Regular success
    }
}
```

### Arrays

Store lists of values for lookups and iteration:

```js
action GetLevelBonus {
    eternal bonusTable = [ 0, 1, 2, 3, 5, 8, 13 ]
    fleeting myBonus = bonusTable[self.Level]  // Zero-indexed
    
    self.CurrentBonus = myBonus
}
```

## Mathematical Operations

### Basic Math
- `+` Addition: `5 + 3` = 8
- `-` Subtraction: `10 - 4` = 6  
- `*` Multiplication: `6 * 2` = 12
- `/` Division: `15 / 3` = 5

### Assignment Shortcuts
- `+=` Add to variable: `amount += 5`
- `-=` Subtract from variable: `health -= damage`
- `++` Add one: `level++`
- `--` Subtract one: `attempts--`

### Common Math Functions
- `Math.max(a, b)` - Choose the larger value
- `Math.min(a, b)` - Choose the smaller value
- `Math.round(value)` - Round to nearest whole number

```js
action CalculateDamage {
    fleeting baseDamage = roll(2d6)
    fleeting strengthBonus = self.STR
    fleeting totalDamage = baseDamage + strengthBonus
    
    // Ensure minimum 1 damage
    totalDamage = Math.max(totalDamage, 1)
    
    self.Target.HP -= totalDamage
}
```

## Comparisons and Conditions

### Comparison Operators
- `<` Less than
- `>` Greater than  
- `<=` Less than or equal
- `>=` Greater than or equal
- `==` Equal to
- `equals` Alternative equal to
- `!=` Not equal to

### Simple Conditions

```js
action LevelUpCheck {
    if (self.Experience >= 1000) {
        self.Level++
        self.Experience -= 1000
        self.MaxHP += roll(1d10)
        
        chat LevelUp {
            self.Name + " levels up!"
            "Now level " + self.Level
        }
    }
}
```

### Multiple Conditions

```js
action UsePotion {
    if (self.HP < self.MaxHP and self.Potions > 0) {
        self.HP += roll(2d4 + 2)
        self.Potions--
        
        // Don't exceed maximum
        if (self.HP > self.MaxHP) {
            self.HP = self.MaxHP
        }
        
        chat UsePotion {
            "Used a healing potion!"
            tag self.HP
        }
    }
}
```

## Dice Rolling

Roll dice and use the results in your calculations:

```js
action Attack {
    fleeting attackRoll = roll(d20 + self.AttackBonus)
    fleeting damage = roll(1d8 + self.STR)
    
    if (attackRoll >= self.Target.AC) {
        self.Target.HP -= damage
        
        chat Attack {
            "Hit for " + damage + " damage!"
            tag attackRoll
            tag damage
        }
    } else {
        chat Attack {
            "Attack missed!"
            tag attackRoll
        }
    }
}
```

### Roll Properties

When you roll dice, the result has special properties you can access:

```js
action DetailedAttack {
    fleeting attackRoll = roll(d20 + 5)
    
    // Use .total to get the final numeric result
    if (attackRoll.total >= self.Target.AC) {
        self.Target.HP -= roll(1d8).total
        
        chat Attack {
            "Attack roll: " + attackRoll.total
            "Hit for damage!"
        }
    }
}
```

**Roll Object Properties:**
- `.total` - The final calculated result as a number
- `._total` - Alternative syntax for accessing the total (both work the same)
- Direct usage - Rolls can be used directly in comparisons and math

**Important Note:** When accessing roll totals in calculations or conditions, you can either:
- Use `.total` property: `attackRoll.total >= 15`
- Use the roll directly: `attackRoll >= 15` (automatically uses total)
- Use `._total` property: `amount._total` (alternative syntax)

### Common Dice Patterns
- `roll(d20)` - Twenty-sided die
- `roll(2d6)` - Two six-sided dice
- `roll(d8 + 3)` - Eight-sided die plus 3
- `roll(d20 + self.Skill)` - Use character attributes

## Simple Actions

Actions create buttons on character sheets that run your logic:

```js
action Rest {
    self.HP = self.MaxHP
    self.MP = self.MaxMP
    
    chat Rest {
        self.Name + " takes a rest and recovers!"
    }
}

action UseSkill {
    fleeting skillRoll = roll(d20 + self.SkillBonus)
    eternal difficulty = 15
    
    if (skillRoll >= difficulty) {
        chat Success {
            "Skill check succeeded!"
            tag skillRoll
        }
    } else {
        chat Failure {
            "Skill check failed."
            tag skillRoll
        }
    }
}
```

## Chat Cards

Chat cards display information and results in the game chat:

```js
chat AttackResult {
    "Rolling for attack!"
    attackRoll
    damage
    tag self.WeaponType
    tag self.Target.Name
}
```

**Chat card elements:**
- **Plain text** - `"Attack hits!"` 
- **Variables** - `attackRoll` shows the value
- **Tagged items** - `tag self.Weapon` shows as small boxes
- **Character properties** - `self.Name` displays character data

## Accessing Character Data

### Self Properties
Access the current character's data with `self.`:

```js
action ShowInfo {
    chat CharacterInfo {
        "Character: " + self.Name
        "Level: " + self.Level  
        "HP: " + self.HP + "/" + self.MaxHP
        tag self.Class
    }
}
```

### Common Self Properties
- `self.Name` - Character's name
- `self.Level` - Character's level
- `self.HP` - Current hit points
- `self.MaxHP` - Maximum hit points
- Any field you've defined on your actor

## Practical Examples

### Health Potion
```js
action DrinkPotion {
    if (self.HP < self.MaxHP and self.Potions > 0) {
        fleeting healing = roll(2d4 + 2)
        self.HP += healing
        self.Potions--
        
        // Cap at maximum
        if (self.HP > self.MaxHP) {
            self.HP = self.MaxHP
        }
        
        chat Healing {
            "Healed for " + healing + " HP!"
            tag self.HP
        }
    }
}
```

### Skill Check with Degrees of Success
```js
action PerformSkill {
    fleeting roll = roll(d20) + self.SkillMod
    eternal easy = 10
    eternal medium = 15
    eternal hard = 20
    
    if (roll >= hard) {
        chat SkillResult {
            "Exceptional success!"
            tag roll
        }
        self.Experience += 100
    }
    else if (roll >= medium) {
        chat SkillResult {
            "Good success!"
            tag roll
        }
        self.Experience += 50
    }
    else if (roll >= easy) {
        chat SkillResult {
            "Basic success."
            tag roll
        }
        self.Experience += 25
    }
    else {
        chat SkillResult {
            "Failed attempt."
            tag roll
        }
    }
}
```

### Level Up System
```js
action CheckLevelUp {
    eternal baseXP = 1000
    fleeting requiredXP = baseXP * self.Level
    
    if (self.Experience >= requiredXP and self.Level < 20) {
        self.Experience -= requiredXP
        self.Level++
        
        fleeting hpGain = roll(1d8) + self.CON
        self.MaxHP += hpGain
        self.HP = self.MaxHP
        
        chat LevelUp {
            "LEVEL UP!"
            "Now level " + self.Level
            "Gained " + hpGain + " max HP"
            tag self.MaxHP
        }
    }
}
```

## Next Steps

Once you're comfortable with basic logic:

- **[Advanced Logic](Advanced-Logic)** - Learn functions, loops, and complex automation
- **[Interactivity](Interactivity)** - Master actions, prompts, and user interaction  
- **[Recipes](Recipes)** - Copy-paste solutions for typical RPG mechanics

Ready for more? Move on to [Advanced Logic](Advanced-Logic) to learn about functions and complex game mechanics!