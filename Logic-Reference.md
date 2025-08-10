# Logic Reference

Complete syntax reference for ISDL logic constructs, functions, and expressions.

## Variables

### Variable Declaration
```js
fleeting <name> = <value>  // Mutable variable
eternal <name> = <value>   // Immutable constant
```

### Variable Types
Variables can hold any value type:
```js
fleeting number = 42
fleeting text = "Hello"
fleeting boolean = true
fleeting array = [1, 2, 3, 4]
fleeting roll = roll(2d6)
```

### Array Access
```js
fleeting value = array[index]      // Get element at index
fleeting dynamic = array[variable] // Use variable as index
```

## Mathematical Operations

### Arithmetic Operators
| Operator | Description | Example |
|----------|-------------|---------|
| `+` | Addition | `5 + 3` |
| `-` | Subtraction | `10 - 4` |
| `*` | Multiplication | `6 * 2` |
| `/` | Division | `15 / 3` |

### Assignment Operators
| Operator | Description | Example | Equivalent |
|----------|-------------|---------|------------|
| `+=` | Add and assign | `x += 5` | `x = x + 5` |
| `-=` | Subtract and assign | `x -= 3` | `x = x - 3` |
| `*=` | Multiply and assign | `x *= 2` | `x = x * 2` |
| `/=` | Divide and assign | `x /= 4` | `x = x / 4` |
| `++` | Increment | `x++` | `x = x + 1` |
| `--` | Decrement | `x--` | `x = x - 1` |

### Mathematical Functions
| Function | Description | Example |
|----------|-------------|---------|
| `Math.abs(value)` | Absolute value | `Math.abs(-5)` → `5` |
| `Math.ceil(value)` | Round up | `Math.ceil(4.3)` → `5` |
| `Math.floor(value)` | Round down | `Math.floor(4.7)` → `4` |
| `Math.round(value)` | Round to nearest | `Math.round(4.6)` → `5` |
| `Math.max(a, b, ...)` | Maximum value | `Math.max(5, 10, 3)` → `10` |
| `Math.min(a, b, ...)` | Minimum value | `Math.min(5, 10, 3)` → `3` |
| `Math.random()` | Random 0-1 | `Math.random()` → `0.747...` |

## Comparison Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `<` | Less than | `x < 5` |
| `>` | Greater than | `x > 10` |
| `<=` | Less than or equal | `x <= 5` |
| `>=` | Greater than or equal | `x >= 10` |
| `==` | Equal to | `x == 5` |
| `!=` | Not equal to | `x != 5` |
| `equals` | Alternative equality | `x equals "text"` |
| `!equals` | Alternative inequality | `x !equals "text"` |

## Logical Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `and` | Logical AND | `a > 5 and b < 10` |
| `or` | Logical OR | `a == 1 or b == 2` |
| `!` | Logical NOT | `!isAlive` |

## Existence Checks

| Operator | Description | Example |
|----------|-------------|---------|
| `exists` | Value exists | `self.OptionalField exists` |
| `!exists` | Value doesn't exist | `self.OptionalField !exists` |

## Conditional Statements

### If Statement Syntax
```js
if (condition) {
    // statements
}
else if (condition) {
    // statements  
}
else {
    // statements
}
```

### Ternary Operator
```js
fleeting result = condition ? valueIfTrue : valueIfFalse
```

## Functions

### Function Definition
```js
function <name>(<parameters>) returns <returnType> {
    // function body
    return <value>
}
```

### Parameter Syntax
```js
function name(type paramName) returns returnType { }           // Required parameter
function name(type paramName = defaultValue) returns type { }  // Default parameter
```

### Return Types
- `number` - Numeric value
- `boolean` - True/false value  
- `string` - Text value
- `nothing` - No return value (void)

### Function Call
```js
self.functionName(parameters)
```

## Property Access

### Self Properties
```js
self.PropertyName              // Direct property access
self[self.dynamicProperty]     // Dynamic property lookup
self.property.subProperty      // Nested property access
```

### Parent Properties  
```js
parent.PropertyName                    // Parent document property
parent[self.dynamicProperty]           // Dynamic parent lookup
parent.property.subProperty            // Nested parent access
```

### Target Properties
```js
target.PropertyName            // Target document property
target.property.subProperty    // Nested target access
```

### Special Self Properties
```js
self.Name                      // Document name
self.Description               // Document description
self.Image                     // Document image
self.DocumentType             // Document type (actor/item)
self.EditMode                 // Current edit mode
self.Effects                  // Active effects
```

## System Properties

### User Properties
```js
User.isGM                     // Boolean: Is user a GM?
User.name                     // String: User's name
```

### Combat Properties
```js
Combat.isMyTurn               // Boolean: Is it this character's turn?
Combat.isNotMyTurn           // Boolean: Is it NOT this character's turn?
```

### Combat Methods
```js
Combat.nextTurn()             // Advance to next turn
Combat.end()                  // End combat
```

## Dice Rolling

### Roll Syntax
```js
roll(diceExpression)
```

### Dice Expression Examples
```js
roll(d20)                     // Single d20
roll(2d6)                     // Two d6 dice
roll(3d8 + 5)                 // Three d8 plus 5
roll(d20 + self.Modifier)     // d20 plus character modifier
roll(self.DiceCount + "d6")   // Dynamic dice count
```

### Roll Properties
```js
fleeting diceRoll = roll(2d6)
diceRoll.total                // Total result
diceRoll.dice                 // Individual die results
```

## Chat Cards

### Chat Card Syntax
```js
chat <name> {
    <content>
    <content>
    tag <content>
    flavor <content>
}
```

### Chat Card Content Types
```js
chat Example {
    "Literal text"             // Plain text
    variableName              // Variable value  
    self.PropertyName         // Property value
    tag self.Property         // Tagged property (small box)
    flavor "Description"      // Flavor text
}
```

### Advanced Chat Card
```js
chat AttackResult {
    success ? "Hit!" : "Miss!"          // Conditional content
    "Damage: " + damage                 // String concatenation
    tag self.WeaponType                // Tagged weapon
    tag target.Name                    // Tagged target
    self.AttackDescription             // Property content
}
```

## Loops and Iteration

### Each Loop Syntax
```js
each <variable> in <collection> {
    // loop body
}
```

### Collection Types
```js
each item in self.Equipment { }        // Property collection
each skill in self.Skills { }         // Document array
each bonus in bonusArray { }          // Variable array
each level in [1 to self.Level] { }   // Number range
```

### Number Range Syntax
```js
[startNumber to endNumber]            // Inclusive range
[1 to 10]                            // Numbers 1 through 10
[self.MinLevel to self.MaxLevel]     // Dynamic range
```

## Actions

### Action Syntax
```js
[modifiers] action <name>(<parameters>) {
    // action body
}
```

### Action Modifiers
```js
quick action Name { }                 // Quick action
macro action Name { }                // Macro action
```

### Action Parameters
| Parameter | Description | Example |
|-----------|-------------|---------|
| `visibility:` | Control visibility | `visibility: Visibility.gmOnly` |
| `icon:` | Action icon | `icon: "fa-solid fa-sword"` |
| `color:` | Action color | `color: "#FF0000"` |
| `label:` | Action label | `label: "Custom Name"` |

### Visibility Values
| Value | Description |
|-------|-------------|
| `Visibility.unlocked` | Fully visible and editable |
| `Visibility.default` | Standard visibility |
| `Visibility.secret` | Hidden from players, visible to GMs |
| `Visibility.edit` | Only visible in edit mode |
| `Visibility.play` | Only visible in play mode |
| `Visibility.gmEdit` | GMs can edit, players view |
| `Visibility.gmOnly` | Only visible to GMs |
| `Visibility.readonly` | Visible but not interactive |
| `Visibility.locked` | Locked from interaction |
| `Visibility.hidden` | Completely hidden |

## Event Handlers

### Hook Handler Syntax
```js
on <eventName>(<parameters>) {
    // event handling code
}
```

### Combat Events
| Event | Description | Parameters |
|-------|-------------|------------|
| `combatStart` | Combat begins | None |
| `combatEnd` | Combat ends | None |
| `turnStart` | Character's turn starts | None |
| `turnEnd` | Character's turn ends | None |
| `turnIsNext` | Character's turn is next | None |
| `roundStart` | Combat round starts | None |
| `roundEnd` | Combat round ends | None |

### Health Events
| Event | Description | Parameters |
|-------|-------------|------------|
| `preApplyDamage` | Before damage applied | `number amount, string damageType` |
| `appliedDamage` | After damage applied | `number amount` |
| `preApplyHealing` | Before healing applied | `number amount` |
| `appliedHealing` | After healing applied | `number amount` |
| `preApplyTemp` | Before temp HP applied | `number amount` |
| `appliedTemp` | After temp HP applied | `number amount` |
| `death` | Character reaches 0 HP | None |

## Interactive Prompts

### Prompt Syntax
```js
fleeting result = prompt(<parameters>) {
    <field definitions>
}
```

### Prompt Parameters
| Parameter | Description | Example |
|-----------|-------------|---------|
| `target:` | Who sees prompt | `target: "user"` |
| `label:` | Window title | `label: "Choose Action"` |
| `icon:` | Window icon | `icon: "fa-solid fa-question"` |
| `width:` | Window width | `width: 400` |
| `height:` | Window height | `height: 300` |
| `location:` | Window position | `location: 100, 200` |
| `limit:` | Time limit | `limit: 30 seconds` |

### Prompt Target Values
- `"user"` - Current user
- `"gm"` - Game master
- `"target"` - Targeted player

### Time Units
- `ms` - Milliseconds
- `seconds` - Seconds
- `minutes` - Minutes

## Timing and Audio

### Wait Syntax
```js
wait <duration> <unit>
```

### Audio Playback
```js
play(file: "path/to/audio.wav", volume: 75)
```

### Audio Parameters
| Parameter | Description | Default |
|-----------|-------------|---------|
| `file:` | Audio file path | Required |
| `volume:` | Volume 0-100 | System default |

## Type Checking

### Document Type Checks
```js
target is Actor               // Check if target is actor
target is Item               // Check if target is item
parent is Actor              // Check parent document type
```

## Update Methods

### Document Updates
```js
update self                  // Refresh current document
update parent               // Refresh parent document
self.update()              // Alternative self update
self.delete()              // Delete current document
```

## Debug and Logging

### Log Function
```js
log(message1, message2, ...)  // Output to console
```

### Log Examples
```js
log("Debug message")
log("Value:", variable)
log("Multiple", "values", 123, true)
```

## JavaScript Escape Hatch

### JavaScript Block Syntax
```js
@js{ JavaScript code here }
```

### JavaScript Examples
```js
action JSExample {
    @js{ const value = Math.sqrt(25); }
    fleeting result = self.BaseValue + @js{ value }
    
    @js{ console.log("Custom JavaScript executed"); }
}
```

## Expression Precedence

Operations are evaluated in this order (highest to lowest precedence):

1. **Parentheses** - `(expression)`
2. **Negation** - `!expression`, `-expression`  
3. **Multiplication/Division** - `*`, `/`
4. **Addition/Subtraction** - `+`, `-`
5. **Comparisons** - `<`, `>`, `<=`, `>=`, `==`, `!=`, `equals`, `!equals`
6. **Logical AND** - `and`
7. **Logical OR** - `or`

### Precedence Examples
```js
fleeting result = 5 + 3 * 2        // = 11 (not 16)
fleeting result = (5 + 3) * 2      // = 16
fleeting result = x > 5 and y < 10  // Comparison before AND
```

## Common Patterns

### Null-Safe Operations
```js
if (self.OptionalProperty exists and self.OptionalProperty > 0) {
    // Safe to use property
}
```

### Array Bounds Checking
```js
if (index >= 0 and index < array.length) {
    fleeting value = array[index]
}
```

### Safe Division
```js
fleeting result = divisor != 0 ? dividend / divisor : 0
```

### Complex Conditionals
```js
if ((self.Level >= 5 and self.Class equals "Mage") or 
    (self.Level >= 8 and self.HasSpecialTraining)) {
    // Complex condition logic
}
```

This reference covers all ISDL logic syntax. For practical examples, see [Basic Logic](Basic-Logic), [Advanced Logic](Advanced-Logic), and [Interactivity](Interactivity).