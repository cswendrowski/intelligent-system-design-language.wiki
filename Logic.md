# Logic

The Intelligent System Design Language (ISDL) provides a comprehensive logic system for implementing game mechanics, calculations, and interactive behaviors within your tabletop RPG systems. This logic system is designed to be accessible to non-programmers while being powerful enough to handle complex game rules.

## Variables

Variables in ISDL store data that can be used in calculations, conditions, and game logic. There are two types of variables based on their mutability.

### Fleeting Variables

Fleeting variables can change their values during execution. They are ideal for temporary calculations, counters, and values that need to be modified during gameplay.

**Syntax:** `fleeting <name> = <value>`

**Examples:**
```js
fleeting amount = 0
amount += self.STR

fleeting damageRoll = roll(2d6 + 3)
fleeting totalBonus = self.Level + self.Attribute.mod
fleeting total = damageRoll.total + totalBonus
fleeting counter = 1
counter++
```

### Eternal Variables

Eternal variables are constants that never change once defined. They're perfect for configuration values, thresholds, and game constants that remain the same throughout gameplay.

**Syntax:** `eternal <name> = <value>`

**Examples:**
```js
eternal targetNumber = 15
eternal maxLevel = 20
eternal baseHealthPerLevel = 10

if (self.STR < targetNumber) { 
    // Handle failure case
}
```

### Arrays

Both fleeting and eternal variables support array syntax for storing lists of values. Arrays are zero-indexed.

**Examples:**
```js
fleeting levelToBonus = [ 1, 2, 4, 6, 8 ]
eternal damageTypes = [ "Fire", "Ice", "Lightning", "Poison" ]
eternal difficultyModifiers = [ -2, -1, 0, 1, 2, 3 ]

// Accessing array elements by index (zero-based)
fleeting bonusAtLevel3 = levelToBonus[2]  // Gets value 4 (third element)
fleeting selectedDamage = damageTypes[0]  // Gets "Fire" (first element)

// Dynamic array access using variables
fleeting currentLevel = self.Level
fleeting levelBonus = levelToBonus[currentLevel - 1]  // Adjust for zero-based indexing
```

## Mathematical Operations

ISDL supports a full range of mathematical operations for calculations and data manipulation.

### Basic Arithmetic

* `+` - Addition: `5 + 5` or `self.STR + 3`
* `-` - Subtraction: `10 - self.penalty` or `maxHP - currentDamage`
* `*` - Multiplication: `self.Level * 2` or `baseDamage * criticalMultiplier`
* `/` - Division: `self.Experience / 100` or `totalPoints / numberOfPlayers`

### Assignment Operators

* `+=` - Add and assign: `amount += 5` (equivalent to `amount = amount + 5`)
* `-=` - Subtract and assign: `currentHP -= damage`
* `*=` - Multiply and assign: `damage *= criticalMultiplier`
* `/=` - Divide and assign: `totalCost /= numberOfPartyMembers`

### Increment/Decrement

* `++` - Increment by 1: `level++` (equivalent to `level += 1`)
* `--` - Decrement by 1: `attempts--` (equivalent to `attempts -= 1`)

### Advanced Mathematical Examples

```js
action CalculateDamage {
    fleeting baseDamage = self.Weapon.Damage
    fleeting strengthBonus = self.STR.mod
    fleeting totalDamage = baseDamage + strengthBonus
    
    // Apply critical hit multiplier
    if (self.IsCritical) {
        totalDamage *= 2
    }
    
    // Apply damage reduction
    totalDamage -= self.Target.DamageReduction
    
    // Ensure minimum damage
    if (totalDamage < 1) {
        totalDamage = 1
    }
}
```

### Built-in Mathematical Functions

ISDL provides access to common mathematical functions through the `Math` object:

#### Single Parameter Functions
* `Math.abs(value)` - Absolute value: `Math.abs(-5)` returns `5`
* `Math.ceil(value)` - Round up: `Math.ceil(4.3)` returns `5`
* `Math.floor(value)` - Round down: `Math.floor(4.7)` returns `4`
* `Math.round(value)` - Round to nearest integer: `Math.round(4.6)` returns `5`

#### Multi-Parameter Functions
* `Math.max(value1, value2, ...)` - Maximum value: `Math.max(5, 10, 3)` returns `10`
* `Math.min(value1, value2, ...)` - Minimum value: `Math.min(5, 10, 3)` returns `3`

#### No-Parameter Functions
* `Math.random()` - Random number between 0 and 1

**Examples:**
```js
action CalculateStats {
    fleeting rawStr = self.BaseSTR + roll(2d6) - 7
    fleeting finalStr = Math.max(1, rawStr)  // Minimum of 1
    
    fleeting damageVariance = Math.random() * 0.2  // ±10% variance
    fleeting adjustedDamage = Math.round(self.WeaponDamage * (1 + damageVariance))
    
    fleeting healthBonus = Math.ceil(self.CON.mod / 2)
}
```

## Logical Comparisons and Conditions

ISDL provides comprehensive comparison operators and conditional logic for implementing game rules and decision-making.

### Comparison Operators

* `<` - Less than: `self.Level < 5`
* `>` - Greater than: `self.STR > 15`
* `<=` - Less than or equal to: `self.HP <= self.MaxHP / 2`
* `>=` - Greater than or equal to: `self.Experience >= requiredXP`
* `==` - Equal to: `self.Class == "Warrior"`
* `equals` - Alternative equality: `self.Status equals "Poisoned"`
* `!=` - Not equal to: `self.Class != "Warrior"`
* `!equals` - Alternative non-equality: `self.Status !equals "Poisoned"`

### Logical Operators

* `and` - Logical AND: `self.Level >= 5 and self.Class == "Mage"`
* `or` - Logical OR: `self.HP <= 0 or self.Status == "Unconscious"`

### Existence Checks

* `exists` - Check if a value exists: `self.OptionalProperty exists`
* `!exists` - Check if a value doesn't exist: `self.OptionalProperty !exists`

### Grouping and Negation

* `( <Expression> )` - Group expressions for precedence: `(self.STR + self.DEX) > 20`
* `-( <Expression> )` - Negate grouped expressions: `-(self.Penalty < 0)`

### Conditional Statements

ISDL supports full if/else if/else conditional logic:

```js
if (self.HP <= 0) {
    // Character is unconscious
    self.Status = "Unconscious"
    self.Actions = 0
}
else if (self.HP <= self.MaxHP / 4) {
    // Character is critically wounded
    self.Status = "Critical"
    self.MovementSpeed /= 2
}
else if (self.HP <= self.MaxHP / 2) {
    // Character is wounded
    self.Status = "Wounded"
    self.ActionPenalty = -2
}
else {
    // Character is healthy
    self.Status = "Healthy"
}
```

### Complex Conditional Examples

```js
// Multiple condition checking
if (self.Level >= 5 && self.Class equals "Mage" && self.MP >= 10) {
    // Can cast advanced spells
}

// Nested conditions
if (self.IsInCombat) {
    if (self.Initiative > enemy.Initiative) {
        // Player goes first
        if (self.Weapon equals "Ranged") {
            // Apply ranged combat bonuses
        }
    }
}
```

## Functions

Functions allow you to define reusable logic that can be called from actions, other functions, or expressions. This promotes code reuse and helps organize complex calculations.

### Function Definition Syntax

**Syntax:** `function <name>(<parameters>) returns <type> { <body> }`

**Parameters:**
- Functions can accept parameters of any field type
- Parameters can have default values
- Parameters become variables accessible within the function

**Return Types:**
- `number` - Returns a numeric value
- `boolean` - Returns true/false
- `string` - Returns text
- `nothing` - Function doesn't return a value (void)

### Basic Function Examples

```js
// Simple calculation function
function calculateDamageBonus(string weaponType) returns number {
    if (weaponType equals "Sword") {
        return 5
    }
    else if (weaponType equals "Axe") {
        return 8
    }
    else {
        return 2
    }
}

// Function with default parameter
function applyLevelBonus(number baseValue, number multiplier = 1) returns number {
    fleeting bonus = self.Level * multiplier
    return baseValue + bonus
}

// Boolean check function
function canLevelUp() returns boolean {
    return self.Experience >= (self.Level * 1000) and self.Level < 20
}
```

### Function Calls

Functions are called using dot notation: `self.functionName(parameters)`

```js
action Attack {
    fleeting weaponDamage = roll(2d6)
    fleeting damageBonus = self.calculateDamageBonus(self.WeaponType)
    fleeting totalDamage = weaponDamage + damageBonus
    
    // Use boolean function
    if (self.canLevelUp()) {
        // Show level up option
    }
}
```

### Advanced Function Examples

```js
// Function that performs complex calculations
function calculateCriticalHit(number baseDamage, string damageType) returns number {
    fleeting multiplier = 2
    
    // Different crit multipliers by damage type
    if (damageType equals "Fire") {
        multiplier = 3
    }
    else if (damageType equals "Ice") {
        multiplier = 2.5
    }
    
    // Apply character bonuses
    if (self.Class equals "Rogue") {
        multiplier += 0.5
    }
    
    return baseDamage * multiplier
}

// Function with multiple parameters and complex logic
function evaluateSkillCheck(string skillName, number difficulty, boolean hasAdvantage = false) returns boolean {
    fleeting skillBonus = parent[skillName].mod
    fleeting roll1 = roll(d20)
    fleeting finalRoll = roll1
    
    if (hasAdvantage) {
        fleeting roll2 = roll(d20)
        finalRoll = Math.max(roll1, roll2)
    }
    
    fleeting total = finalRoll + skillBonus + self.Level
    return total >= difficulty
}

// Function that returns nothing but performs actions
function setupCombat() returns nothing {
    self.HP = self.MaxHP
    self.Initiative = roll(d20) + self.DEX.mod
    self.ActionsRemaining = 3
}
```

## Actions

Actions are interactive elements that execute logic when triggered by button click

### Basic Action Syntax

**Syntax:** `action <ID> { <METHOD> }`

```js
action LevelUp {
    self.Experience -= self.Level * 1000
    self.Level++
    self.MaxHP += roll(1d10) + self.CON.mod
    self.SkillPoints += 3
}
```

### Conditional Actions

Actions can be conditionally shown or hidden based on game state using visibility parameters.

#### Visibility System

ISDL uses a comprehensive visibility system with the following options:

* `Visibility.unlocked` - Fully visible and editable by all users
* `Visibility.default` - Standard visibility (same as unlocked)
* `Visibility.secret` - Hidden from players, visible to GMs
* `Visibility.edit` - Only visible in edit mode
* `Visibility.play` - Only visible in play mode
* `Visibility.gmEdit` - Only GMs can edit, players can view
* `Visibility.gmOnly` - Only visible to GMs
* `Visibility.readonly` - Visible but not clickable/editable
* `Visibility.locked` - Completely locked from interaction
* `Visibility.hidden` - Completely hidden from view

Actions can be conditionally shown or hidden based on game state using visibility parameters:

#### Conditional Visibility
```js
action LevelUp(visibility: self.Experience >= (self.Level * 1000) ? Visibility.default : Visibility.hidden) {
    self.Experience -= self.Level * 1000
    self.Level++
}

action CastSpell(visibility: self.MP >= 5 and !self.IsStunned ? Visibility.default : Visibility.readonly) {
    self.MP -= 5
    // Spell logic here
}
```

#### Role-Based Visibility
```js
action SecretAbility(visibility: self.Level >= 10 ? Visibility.default : Visibility.hidden) {
    // Only visible to high-level characters
    self.SecretPower++
}

action AdminFunction(visibility: User.isGM ? Visibility.default : Visibility.hidden) {
    // Only visible to game masters
}

// More visibility examples
action PlayerAction(visibility: User.isGM ? Visibility.readonly : Visibility.default) {
    // GMs can see but not click, players can use normally
    self.PlayerActions++
}

action SecretGMTool(visibility: Visibility.gmOnly) {
    // Always hidden from players, always visible to GMs
    self.GMNotes = "Secret information"
}

action ConditionalSpell(visibility: {
    if (self.Level < 5) {
        return Visibility.hidden
    }
    else if (self.MP < 10) {
        return Visibility.readonly
    }
    else {
        return Visibility.default
    }
}) {
    self.MP -= 10
    // Cast powerful spell
}
```

### Action Styling

Actions support visual customization with icons and colors:

```js
action AttackWithFire(icon: "fa-solid fa-fire", color: "#FF4500") {
    fleeting damage = roll(2d6 + self.STR.mod)
    self.Target.HP -= damage
}

action Heal(icon: "fa-solid fa-heart", color: "#32CD32") {
    fleeting healing = roll(1d8) + self.WIS.mod
    self.HP += healing
}

action StealthMode(icon: "fa-solid fa-mask", color: "#4B0082") {
    self.IsHidden = true
    self.MovementSpeed *= 2
}
```

### Advanced Action Examples

```js
action ComplexAttack {
    eternal criticalThreshold = 20
    fleeting attackRoll = roll(d20 + self.AttackBonus)
    fleeting isCritical = attackRoll >= criticalThreshold
    
    fleeting damage = roll(self.Weapon.DamageDice + self.STR.mod)
    
    if (isCritical) {
        damage *= 2
        self.CriticalHits++
    }
    
    if (self.Target.AC <= attackRoll) {
        self.Target.HP -= damage
        
        chat AttackResult {
            "Attack hits!"
            tag attackRoll
            tag damage
            tag isCritical ? "Critical Hit!" : "Normal Hit"
        }
    } else {
        chat AttackResult {
            "Attack misses!"
            tag attackRoll
            tag self.Target.AC
        }
    }
}
```

## Dice Rolling

ISDL provides comprehensive dice rolling capabilities using Foundry VTT's dice syntax.

### Basic Roll Syntax

**Syntax:** `<variable> = roll(<formula>)`

```js
fleeting attack = roll(d20)
fleeting damage = roll(2d6 + 3)
fleeting initiative = roll(d20 + self.DEX.mod)
```

### Advanced Roll Formulas

```js
// Multiple dice types
fleeting complexRoll = roll(1d20 + 2d6 + 1d4)

// Using character attributes
fleeting skillCheck = roll(d20 + self.Skill.mod + self.Level)

// Dynamic formulas
fleeting levelBasedDamage = roll(self.Level + "d6" + " + " + self.STR.mod)

// Referencing other properties
fleeting weaponAttack = roll(d20 + parent[self.WeaponType].AttackBonus)
```

### Roll Examples in Context

```js
action MakeSavingThrow {
    eternal saveDC = 15
    fleeting saveRoll = roll(d20 + self.WIS.mod)
    
    if (saveRoll >= saveDC) {
        chat SaveResult {
            "Saving throw successful!"
            tag saveRoll
        }
    } else {
        self.HP -= roll(3d6)
        chat SaveResult {
            "Saving throw failed!"
            tag saveRoll
            "Take damage!"
        }
    }
}
```

**Note:** When using Dice So Nice module, dice will physically roll in 3D when the roll is sent to chat.

## Chat Cards

Chat cards provide a rich way to display information, rolls, and results in the game chat.

### Basic Chat Card Syntax

**Syntax:** `chat <ID> { <BODY> }`

The chat card body can contain:
* Fleeting or eternal variables
* Property references
* Literal strings and numbers
* Tagged properties for special formatting

### Simple Chat Card Examples

```js
chat SimpleMessage {
    "Hello, world!"
    self.CharacterName
    42
}

fleeting rollResult = roll(2d10)
chat RollDisplay {
    "Roll Result:"
    rollResult
    self.BonusModifier
}
```

### Tagged Properties

Properties can be tagged for special rendering as small boxes at the bottom of the chat card:

```js
chat DetailedAttack {
    "Initiating attack sequence..."
    attackRoll
    damage
    tag self.WeaponType
    tag self.Target
    tag self.Range
    tag self.AttackModifiers
    self.SpecialEffects
}
```

### Comprehensive Chat Card Example

```js
action PerformAbilityCheck {
    eternal difficultyClass = 18
    fleeting abilityRoll = roll(d20 + parent[self.ChosenAttribute].mod)
    fleeting success = abilityRoll >= difficultyClass
    fleeting label = "Ability Check Success!"
    if (!success) {
        label = "Ability Check Failed!"
    }
    
    chat AbilityCheckResult {
        label
        abilityRoll
        tag self.ChosenAttribute
        tag self.Difficulty
        tag self.Circumstances
        tag difficultyClass
        success ? self.SuccessEffect : self.FailureEffect
        self.AdditionalNotes
        self.Effects // Attaches the effects as a drag & drop UX
    }
}
```

## Iteration and Collections

ISDL provides iteration capabilities for working with collections and lists.

### Each Loop Syntax

**Syntax:** `each <ID> in <COLLECTION ID> { <BODY> }`

### Basic Iteration Examples

```js
action CalculateTotalBonus {
    fleeting totalBonus = 0
    
    each item in self.Equipment {
        totalBonus += item.BonusValue
    }
    
    each skill in self.Skills {
        if (skill.IsProficient) {
            totalBonus += skill.ProficiencyBonus
        }
    }
    
    self.TotalBonus = totalBonus
}
```

### Array Iteration

```js
action ProcessLevelBonuses {
    fleeting levelToBonus = [ 1, 2, 4, 6, 8, 10 ]
    fleeting totalLevelBonus = 0
    fleeting index = 0
    
    each bonus in levelToBonus {
        if (self.Level >= index) {
            totalLevelBonus += bonus
        }
        index++
    }
}
```

### Number Range Iteration

You can iterate over ranges of numbers using the range syntax `[start to end]`:

```js
action ProcessMultipleLevels {
    fleeting totalExperience = 0
    
    // Iterate from level 1 to current level
    each level in [1 to self.Level] {
        totalExperience += level * 100
    }
    
    // Iterate over a fixed range
    each round in [1 to 10] {
        fleeting damage = roll(1d6)
        self.TotalDamage += damage
        log("Round " + round + " damage:", damage)
    }
}

action CalculateProgression {
    fleeting progressionBonus = 0
    
    // Dynamic range based on character properties
    each tier in [self.MinTier to self.MaxTier] {
        if (tier <= self.CurrentTier) {
            progressionBonus += tier * 2
        }
    }
}
```

### Complex Iteration Logic

```js
action EvaluateAllConditions {
    fleeting activeConditions = 0
    fleeting totalPenalty = 0
    
    each condition in self.StatusEffects {
        if (condition.IsActive) {
            activeConditions++
            totalPenalty += condition.Penalty
            
            // Apply specific condition effects
            if (condition.Type equals "Poison") {
                self.HP -= roll(1d4)
            }
            else if (condition.Type equals "Blindness") {
                self.AccuracyPenalty += 4
            }
        }
    }
    
    chat ConditionSummary {
        "Active conditions evaluated"
        tag activeConditions
        tag totalPenalty
    }
}
```

## System Properties and Game State

ISDL provides access to various system properties and game state information that can be used in logic and conditions.

### User Properties

Access information about the current user:

* `User.isGM` - Boolean indicating if the current user is the Game Master
* `User.name` - String containing the current user's name

**Examples:**
```js
action AdminFunction {
    if (User.isGM) {
        // Only GMs can perform this action
        self.SpecialPower = true
    }
}

action ShowWelcome {
    chat Welcome {
        "Welcome, " + User.name + "!"
        "Ready to adventure?"
    }
}
```

### Combat Properties

Access combat state information:

* `Combat.isMyTurn` - Boolean indicating if it's the current character's turn
* `Combat.isNotMyTurn` - Boolean indicating if it's NOT the current character's turn

### Combat Methods

Control combat flow:

* `Combat.nextTurn()` - Advance to the next turn in initiative order
* `Combat.end()` - End the current combat

**Examples:**
```js
action EndTurn {
    if (Combat.isMyTurn) {
        Combat.nextTurn()
    }
}

action EmergencyRetreat(visibility: User.isGM ? Visibility.default : Visibility.hidden) {
    Combat.end()
    chat Retreat {
        "Combat has been ended by the GM!"
    }
}
```

### Target Access

Access properties of a targeted document (when applicable):

* `target.PropertyName` - Access properties of the targeted character/item
* `target is DocumentType` - Check if target is of a specific document type

**Examples:**
```js
action AttackTarget {
    if (target is Actor) {
        fleeting damage = roll(2d6) + self.STR.mod
        target.HP -= damage
        
        chat AttackResult {
            "Attacking " + target.Name
            tag damage
            tag target.HP
        }
    }
}

action HealAlly {
    if (target is Actor and target.HP < target.MaxHP) {
        fleeting healing = roll(1d8) + self.WIS.mod
        target.HP += healing
        
        chat HealResult {
            target.Name + " healed for " + healing + " points"
        }
    }
}
```

## Timing and Audio

### Wait/Delay Functionality

ISDL supports adding delays to create timed sequences:

**Syntax:** `wait <duration> <unit>`

**Time Units:**
* `ms` - Milliseconds
* `seconds` - Seconds  
* `minutes` - Minutes

**Examples:**
```js
action DelayedEffect {
    chat Immediate {
        "Spell is charging..."
    }
    
    wait 3 seconds
    
    fleeting damage = roll(4d6)
    self.Target.HP -= damage
    
    chat Delayed {
        "Spell explodes for " + damage + " damage!"
    }
}

action CountdownSequence {
    chat Start { "Countdown starting..." }
    
    wait 1000 ms
    chat Count { "3..." }
    
    wait 1 seconds  
    chat Count { "2..." }
    
    wait 1 seconds
    chat Count { "1..." }
    
    wait 1 seconds
    chat Final { "GO!" }
}
```

### Audio Playback

Play sound effects and music during gameplay:

**Syntax:** `play(file: "path", volume: number)`

**Parameters:**
* `file` - Path to the audio file (required)
* `volume` - Volume level 0-100 (optional, defaults to system volume)

**Examples:**
```js
action PlaySwordStrike {
    play(file: "sounds/sword-hit.wav", volume: 75)
    fleeting damage = roll(1d8) + self.STR.mod
    self.Target.HP -= damage
}

action CastSpell {
    play(file: "sounds/magic-missile.mp3")
    wait 2 seconds
    
    fleeting damage = roll(3d4 + 1)
    self.Target.HP -= damage
    
    play(file: "sounds/explosion.wav", volume: 50)
}
```

## Interactive Prompts

ISDL supports creating interactive prompts that allow users to input data or make choices during gameplay.

### Prompt Syntax

**Syntax:** `prompt(parameters) { fields }`

**Parameters:**
* `target: "user" | "gm" | "target"` - Who should see the prompt
* `label: "text"` - Prompt window title
* `icon: "icon-name"` - Icon for the prompt window
* `location: x, y` - Screen position of the prompt
* `width: number | "auto"` - Width of the prompt window
* `height: number | "auto"` - Height of the prompt window
* `limit: number unit` - Time limit for response

**Examples:**
```js
action GetUserChoice {
    fleeting userInput = prompt(
        target: "user",
        label: "Choose Your Action",
        width: 400,
        height: 300
    ) {
        choice<string> ActionType(choices: ["Attack", "Defend", "Cast Spell"])
        number PowerLevel(min: 1, max: 10, value: 5)
        string TargetName
    }
    
    // Use the input
    if (userInput.ActionType equals "Attack") {
        fleeting damage = roll(userInput.PowerLevel + "d6")
        // Apply damage logic
    }
}

action GMPrompt {
    fleeting gmDecision = prompt(
        target: "gm", 
        label: "GM Decision Required",
        limit: 30 seconds
    ) {
        boolean AllowAction
        string Reasoning
        number DifficultyModifier(min: -5, max: 5)
    }
    
    if (gmDecision.AllowAction) {
        // Continue with action
        fleeting roll = roll(d20) + gmDecision.DifficultyModifier
    }
}
```

## Event Handling (Hook Handlers)

ISDL supports responding to various game events through hook handlers. These allow your system to react automatically to combat events, character changes, and other game state changes.

### Hook Handler Syntax

**Syntax:** `on <eventName>(parameters) { body }`

### Available Events

#### Combat Events
* `combatStart` - Triggered when combat begins
* `combatEnd` - Triggered when combat ends
* `turnIsNext` - Triggered when this character's turn is coming up next
* `turnStart` - Triggered when this character's turn begins  
* `turnEnd` - Triggered when this character's turn ends
* `roundStart` - Triggered at the start of each combat round
* `roundEnd` - Triggered at the end of each combat round

#### Health Events  
* `preApplyDamage` - Triggered before damage is applied
* `preApplyTemp` - Triggered before temporary HP is applied
* `preApplyHealing` - Triggered before healing is applied
* `appliedDamage` - Triggered after damage is applied
* `appliedTemp` - Triggered after temporary HP is applied
* `appliedHealing` - Triggered after healing is applied
* `death` - Triggered when character reaches 0 HP or dies

#### Custom Events
You can also define custom event names and trigger them manually.

### Hook Handler Examples

```js
// Automatic reactions to combat events
on combatStart {
    self.Initiative = roll(d20) + self.DEX.mod
    self.ActionsRemaining = 3
    
    chat CombatStart {
        self.Name + " enters combat!"
        tag self.Initiative
    }
}

on turnStart {
    // Refresh action economy
    self.ActionsRemaining = 3
    self.MovementRemaining = self.Speed
    
    // Apply ongoing effects
    if (self.IsOnFire) {
        self.HP -= roll(1d6)
        chat OngoingDamage {
            self.Name + " takes fire damage!"
        }
    }
}

// React to damage with defensive abilities
on preApplyDamage(number amount, string damageType) {
    if (damageType equals "Fire" and self.FireResistance) {
        amount = Math.floor(amount / 2)
        
        chat Resistance {
            self.Name + " resists fire damage!"
            "Damage reduced from " + amount * 2 + " to " + amount
        }
    }
}

// Death saving throws
on death {
    if (self.Level >= 3) {
        fleeting deathSave = roll(d20)
        
        if (deathSave >= 15) {
            self.HP = 1
            self.Status = "Unconscious"
            
            chat DeathSave {
                self.Name + " makes a miraculous recovery!"
                tag deathSave
            }
        }
    }
}

// Custom event handling
on customBuff {
    self.STR += 2
    self.DEX += 2
    
    wait 10 seconds
    
    self.STR -= 2
    self.DEX -= 2
}
```

## Update and Refresh

ISDL provides methods to update and refresh document state:

### Update Methods

* `update self` - Forces a refresh of the current document's display
* `update parent` - Forces a refresh of the parent document's display
* `self.update()` - Alternative syntax for updating current document
* `self.delete()` - Deletes the current document (use with caution)

**Examples:**
```js
action ModifyStats {
    self.STR += 2
    self.MaxHP = self.CON * 10
    
    // Force UI refresh to show changes
    update self
}

action UpdateParentDocument {
    parent.Experience += 50
    
    // Refresh parent display
    update parent
}
```

## Advanced Action Modifiers

Actions can have special modifiers that change their behavior:

### Quick Actions

**Syntax:** `quick action <name> { ... }`

Quick actions execute faster and may have different UI treatment.

### Macro Actions

**Syntax:** `macro action <name> { ... }`

Macro actions can be called by other actions and integrated with external macro systems.

**Examples:**
```js
quick action FastAttack {
    // Streamlined attack for speed
    fleeting damage = roll(1d8) + self.STR.mod
    self.Target.HP -= damage
}

macro action ReusableHeal {
    fleeting healing = roll(2d4) + self.WIS.mod
    self.HP += healing
    
    chat Healing {
        "Healed for " + healing + " HP"
    }
}

action CallMacro {
    // Can call the macro action
    self.ReusableHeal()
}
```

## Debug and Logging

ISDL provides logging capabilities for debugging and development purposes.

### Log Function

**Syntax:** `log(message1, message2, ...)`

The log function outputs debug information to the browser console. This is useful for troubleshooting logic and understanding variable values during execution.

**Examples:**
```js
action DebugCalculation {
    fleeting damage = roll(2d6) + self.STR.mod
    log("Calculated damage:", damage)
    log("STR modifier:", self.STR.mod)
    log("Character level:", self.Level)
    
    if (damage > 10) {
        log("High damage roll!")
        self.CriticalHits++
    }
    
    log("Final values - Damage:", damage, "Critical hits:", self.CriticalHits)
}

action TrackVariableChanges {
    log("Starting HP:", self.HP)
    
    fleeting healingAmount = roll(2d4) + 3
    log("Healing roll:", healingAmount)
    
    self.HP += healingAmount
    log("HP after healing:", self.HP)
    
    if (self.HP > self.MaxHP) {
        log("HP exceeded maximum, capping at:", self.MaxHP)
        self.HP = self.MaxHP
    }
}
```

## JavaScript Escape Hatch

For advanced users who need functionality beyond ISDL's built-in capabilities, the JavaScript escape hatch provides direct access to JavaScript code generation.

### Escape Hatch Syntax

**Syntax:** `@js{ <JavaScript Code> }`

### Example

```js
action AdvancedCalculation {
    @js{ const complexValue = Math.sqrt(25); }
    fleeting result = self.BaseValue + @js{ complexValue }
    
    @js{ const currentDate = new Date(); }
    @js{ const timestamp = currentDate.getTime(); }
    
    self.LastCalculated = @js{ timestamp }
}
```

## Best Practices and Tips

### Variable Naming
- Use descriptive names: `attackBonus` instead of `ab`
- Use camelCase for consistency: `maxHealthPoints` not `max_health_points`
- Prefix temporary variables: `tempDamage`, `tempBonus`

### Performance Considerations
- Minimize complex calculations in frequently-called actions, such a Each Loops or Event Handlers

### Code Organization
- Group related logic into functions you call from your actions
- Use meaningful chat card names
- Comment complex logic
- Use appropriate visibility levels to control access to actions and features

### Example: Well-Structured Action
```js
action PerformSkillCheck {
    // Constants
    eternal baseDifficulty = 10
    eternal criticalSuccess = 20
    eternal criticalFailure = 1
    
    // Variables
    fleeting skillRoll = roll(d20)
    fleeting totalRoll = skillRoll + self.SkillModifier + self.LevelBonus
    fleeting difficulty = baseDifficulty + self.SituationModifier
    
    // Determine success
    fleeting isSuccess = totalRoll >= difficulty
    fleeting isCriticalSuccess = skillRoll == criticalSuccess
    fleeting isCriticalFailure = skillRoll == criticalFailure
    
    // Apply results
    if (isCriticalSuccess) {
        self.ExperiencePoints += 50
        self.CriticalSuccesses++
    }
    else if (isCriticalFailure) {
        self.CriticalFailures++
        // Apply failure consequences
    }
    else if (isSuccess) {
        self.ExperiencePoints += 10
    }
    
    // Display results
    chat SkillCheckResult {
        isCriticalSuccess ? "Critical Success!" : 
        isCriticalFailure ? "Critical Failure!" :
        isSuccess ? "Success!" : "Failure!"
        
        tag skillRoll
        tag totalRoll
        tag difficulty
        tag self.SkillName
        
        isSuccess ? self.SuccessDescription : self.FailureDescription
    }
}
```

This comprehensive logic system provides the foundation for creating sophisticated tabletop RPG mechanics while remaining accessible to designers without extensive programming backgrounds.