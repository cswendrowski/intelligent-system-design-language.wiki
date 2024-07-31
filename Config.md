**Required**

**Syntax:** `config <ID> { <CHILDREN> }`

Defines basic required info about the System to properly generate.

### Children
`id = "<STRING>"`: A machine-friendly id such as "my-system"

`label = "<STRING>"`: A human-friendly id such as "My System"

`description = "<STRING>"`: A human-friendly description of the system

`author = "<STRING>"`: A human-friendly string of who wrote the system FSDL

### Example
```js
config FabulaUltima {
    label = "Fabula Ultima"
    id = "fabula-ultima"
    description = "Test generation of Fabula Ultima"
    author = "Cody Swendrowski"
}
```