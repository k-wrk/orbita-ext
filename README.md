<div align="center">
  <img src="images/orbita-icon.png" alt="Orbita logo" width="96" height="96" />
  <h1>Orbita — TypeLua &amp; Luax</h1>
  <p>
    <strong>Official language support for <a href="https://k-wrk.github.io/Orbita/">Orbita (<code>ob</code>)</a> in VS Code, Antigravity IDE, and Open VSX editors.</strong>
  </p>
  <p>
    <em>Syntax Highlighting • TypeLua (<code>.tyl</code>) • Fullstack JSX (<code>.luax</code> / <code>.tylx</code>) • Snippets • <code>ob.toml</code> Schema</em>
  </p>

  <p>
    <a href="https://k-wrk.github.io/Orbita/"><img src="https://img.shields.io/badge/docs-k--wrk.github.io%2FOrbita-6366f1?style=flat-square" alt="Documentation" /></a>
    <a href="https://github.com/k-wrk/Orbita"><img src="https://img.shields.io/badge/github-k--wrk%2FOrbita-181717?style=flat-square&logo=github" alt="GitHub" /></a>
    <img src="https://img.shields.io/badge/license-MIT-22c55e?style=flat-square" alt="MIT License" />
  </p>
</div>

---

## Features

### TypeLua (`.tyl`) Syntax Highlighting
Full TextMate grammar tailored for Luau gradual typing and Orbita's standard library:
- Type declarations (`type`, `export type`), annotations (`: string`, `: number`, `T?`), and type casts (`::`)
- Luau modern syntax: compound assignments (`+=`, `..=`), `if ... then ... else ...` expressions, `continue`, and interpolated strings
- Dedicated highlighting for `require("ob:*")` native modules and built-in test runner globals (`describe`, `test`, `expect`)

### Fullstack `.luax` & `.tylx` (JSX in Lua)
Write declarative server-side or compiled UI components with crystal-clear highlighting:
- Distinct scopes for HTML tags (`<section>`, `<input />`) vs. Lua components (`<Layout>`, `<TaskCard />`)
- Fragments (`<>...</>`), string/boolean/expression attributes (`class="card"`, `value={expr}`, `required`)
- Recursive Lua expressions inside `{ ... }`, including nested JSX conditionals

```lua
-- src/server.luax
local http = require("ob:http")

local function Page(props: { title: string })
    return (
        <html lang="en">
            <body>
                <h1>{props.title}</h1>
                <p>Rendered directly in Orbita's Luau VM.</p>
            </body>
        </html>
    )
end

http.serve({ port = 3000 }, function(req)
    return <Page title="Orbita Fullstack" />
end)
```

### Productive Snippets

| Prefix | Expands to |
| :--- | :--- |
| `obcomp` | Typed `.luax` functional component |
| `observe` | `ob:http` server boilerplate (`http.serve`) |
| `obdb` | `ob:sqlite` database setup & table creation |
| `obtest` | `describe` / `test` / `expect` test suite |
| `obreq` | Native stdlib import (`require("ob:<module>")`) |
| `obtype` | `export type` declaration in TypeLua |

### Smart Language Configuration & `ob.toml` Schema
- Auto-closing brackets, quotes, `--[[ ... ]]` block comments, and smart indentation for Lua/Luau and JSX blocks
- Built-in JSON Schema (`schemas/ob.toml.schema.json`) for `[package]`, `[dependencies]`, `[scripts]`, and `[embed]`

---

## Supported Files

| File / Extension | Language ID | Description |
| :--- | :--- | :--- |
| `.tyl` | `typelua` | Orbita TypeLua (gradually typed Luau) |
| `.luax`, `.tylx` | `luax` | TypeLua with embedded JSX components |
| `ob.toml` | `toml` | Orbita project manifest schema |

---

## Getting Started with Orbita

Don't have the `ob` CLI installed yet?

```bash
cargo install --git https://github.com/k-wrk/Orbita.git
ob init my-app
cd my-app
ob run src/main.tyl
```

Explore the full documentation at **[k-wrk.github.io/Orbita](https://k-wrk.github.io/Orbita/)**.

---

## Roadmap

- [x] **v0.1** — TextMate grammars (`.tyl`, `.luax`, `.tylx`), language configuration, snippets, and `ob.toml` schema
- [ ] **v0.2** — JSX auto-closing tags, `ob.toml` Task Provider, and integrated CLI commands (`ob run`, `ob test`, `ob build`)
- [ ] **v0.3** — Full Language Server (`ob lsp`) with real-time diagnostics, `ob:*` autocomplete, hover docs, and go-to-definition

---

## License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for more information.
