# Keywords & Journals Quick Reference

## Keywords Syntax

### Custom Keywords
```isdl
config MySystem {
    keywords {
        KeywordName summary: "Description text"
        KeywordName summary: "Description" icon: "fa-solid fa-icon" color: "#hex"
    }
}
```

### Damage Type Keywords
```isdl
DamageType damageTypeChoice choices: [
    Fire {color: "#dc2626", icon: "fa-solid fa-fire", summary: "Burns"},
    Ice {color: "#2563eb", icon: "fa-solid fa-snowflake"},
    Lightning {color: "#7c3aed", icon: "fa-solid fa-bolt"}
]
```

## Status Effects Syntax

### Basic Status
```isdl
actor Character {
    status StatusName img: "path/to/icon.svg"
}
```

### Conditional Status  
```isdl
actor Character {
    status Dead when: self.HP <= 0 img: "icons/svg/skull.svg"
    status Blessed when: self.Faith > 5 img: "icons/svg/holy-symbol.svg"
}
```

### Death Effect
```isdl
actor Character {
    status Dead when: self.HP <= 0 death img: "icons/svg/skull.svg"
}
```

## Parameters Reference

| Parameter | Purpose | Example |
|-----------|---------|---------|
| `summary:` | Description text | `summary: "Roll twice, take higher"` |
| `icon:` | Font Awesome icon | `icon: "fa-solid fa-fire"` |
| `color:` | Hex color code | `color: "#dc2626"` |
| `label:` | Display name | `label: "Alternative Name"` |
| `img:` | Status effect icon | `img: "icons/svg/fire.svg"` |
| `when:` | Conditional trigger | `when: self.HP <= 0` |

## Generated Journal Structure

```
System Folder
└── System Name Journal
    ├── Keywords Page
    │   ├── Usage Information Box
    │   └── Keyword Entries (with badges)
    ├── Damage Types Page  
    │   ├── Effects Information Box
    │   └── Damage Type Entries (with badges)
    └── Status Effects Page
        ├── Usage Information Box
        └── Status Effect Entries (with conditions)
```

## Condition Operators

| ISDL | Human Readable |
|------|----------------|
| `<=` | is less than or equal to |
| `>=` | is greater than or equal to |
| `<`  | is less than |
| `>`  | is greater than |
| `==` | equals |
| `!=` | does not equal |

## Color Suggestions

### Attributes
```
Strength:     "#dc2626" (red)
Dexterity:    "#16a34a" (green)
Constitution: "#ea580c" (orange)
Intelligence: "#2563eb" (blue)
Wisdom:       "#7c3aed" (purple)
Charisma:     "#db2777" (pink)
```

### Damage Types
```
Fire:      "#dc2626"
Ice:       "#2563eb" 
Lightning: "#7c3aed"
Poison:    "#16a34a"
Necrotic:  "#374151"
Radiant:   "#fbbf24"
```

## Icon Suggestions

### Combat
```
fa-solid fa-sword
fa-solid fa-shield
fa-solid fa-fist-raised
fa-solid fa-magic
```

### Elements
```
fa-solid fa-fire
fa-solid fa-snowflake
fa-solid fa-bolt
fa-solid fa-leaf
```

### Conditions
```
fa-solid fa-skull
fa-solid fa-heart
fa-solid fa-eye-slash
fa-solid fa-running
```

## Best Practices

### Keyword Design
✅ **Keep descriptions concise** - One clear sentence  
✅ **Use consistent colors** - Match your game theme  
✅ **Choose meaningful icons** - Visual recognition helps  
✅ **Group related keywords** - Organize by mechanic type

### Status Effects  
✅ **Test conditions** - Ensure they trigger correctly  
✅ **Use descriptive names** - Clear status identification  
✅ **Provide icons** - Visual indicators for players  
✅ **Mark death effects** - Use the `death` keyword

### Journal Integration
✅ **Enable in settings** - "Create System Journal" must be on  
✅ **Check localization** - All text can be translated  
✅ **Style with CSS** - Use `isdl-` prefixed classes  
✅ **Link from sheets** - Reference with `@keyword` syntax