# Command Line Interface (CLI)

ISDL ships a command line tool that generates a Foundry VTT system from an `.isdl` file **without needing VS Code**. This is useful for:

- Automated builds (CI/CD pipelines, scripts)
- Editors other than VS Code (Neovim, Sublime, Emacs, JetBrains, etc.)
- Quickly regenerating a system from the terminal

The CLI uses the exact same generator as the VS Code extension, so the output is identical.

## Installation

Install globally from npm (requires **Node.js 18+**):

```bash
npm install -g isdl
```

This adds an `isdl` command to your PATH. (The longer alias `intelligent-system-design-language-cli` is also available if you prefer.)

To verify the install:

```bash
isdl --version
```

## Usage

```bash
isdl generate <file> --destination <dir>
```

| Argument / Option | Description |
|-------------------|-------------|
| `<file>` | Path to your `.isdl` (or legacy `.fsdl`) source file |
| `-d`, `--destination <dir>` | The folder to generate the system into — your Foundry **`Data/systems`** folder |

### Example

```bash
isdl generate my-system.isdl --destination "~/FoundryVTT/Data/systems"
```

On success you'll see:

```
Intelligent System generated successfully: <output path>
```

Then launch Foundry and activate your new system, exactly as you would when generating from VS Code.

### Help

```bash
isdl --help
isdl generate --help
```

## Running from a cloned repository

If you've cloned the [repository](https://github.com/cswendrowski/intelligent-system-design-language) instead of installing from npm, you can run the CLI directly after building:

```bash
cd isdl
npm install
npm run build
node ./bin/cli.js generate my-system.isdl --destination "/path/to/Foundry/Data/systems"
```

There's also a convenience script:

```bash
npm run isdl:generate -- generate my-system.isdl --destination "/path/to/Foundry/Data/systems"
```

## Notes

- **Node.js is required.** Generation runs a bundling step (Vite) under the hood, so the machine needs Node installed — but it does **not** need VS Code or Foundry to generate.
- **Dependencies install automatically.** `npm install -g isdl` pulls everything the generator needs, with the correct platform-specific binaries for your OS.
- **Same output as the extension.** Whether you generate from the CLI or from [the VS Code extension](Getting-Started), the generated system is identical.

## Editor-agnostic editing

The CLI handles *compiling*. For *editing* `.isdl` files outside VS Code, ISDL's language server speaks the standard [Language Server Protocol](https://microsoft.github.io/language-server-protocol/), so it can provide diagnostics, completion, and validation in any LSP-capable editor (Neovim, etc.). See the repository for the language server entry point (`out/language/main.cjs`), which runs standalone over `--stdio`.
