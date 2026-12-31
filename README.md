# VaelShell (`vsh`) for Sublime Text (and `bat`/`delta`)

> **Standalone repository:** This is [`vaelworks/sublime-vaelshell`](https://github.com/vaelworks/sublime-vaelshell), the standalone public home of the VaelShell Sublime Text package. In [`vaelworks/vaelshell`](https://github.com/vaelworks/vaelshell) it is consumed as the `editors/sublime` submodule. The layout (syntax file at the repository root) is ready for [Sublime Package Control](https://packagecontrol.io/).

Syntax highlighting and LSP support for VaelShell (`.vsh`, `.vash`, `.vshm`) in [Sublime Text](https://www.sublimetext.com), reusing the Sublime syntax grammar (copied verbatim from `editors/fresh/grammars/vaelshell.sublime-syntax` in `vaelworks/vaelshell`) and the `vsh lsp` server. The same grammar file also drives highlighting in `bat` (and tools using bat's asset cache, such as `delta`).

## Contents

- `vaelshell.sublime-syntax` — Sublime-syntax grammar (`file_extensions: [vsh, vash, vshm]`, `scope: source.vsh`) covering shebangs, comments, heredocs, strings & interpolations, attributes, keywords, types, reserved globals/`$vars`, numbers/durations, flags, and pipes/redirects. Originally copied verbatim from the Fresh copy (`editors/fresh/grammars/vaelshell.sublime-syntax` in `vaelworks/vaelshell`); keep it in sync with that copy.

## Prerequisites

Build and install `vsh` so it is available on your `PATH`:

```sh
blood build vaelshell.cli.main -o ./vsh
install -m755 ./vsh ~/.local/bin/vsh
```

## Sublime Text: install the syntax

1. **Preferences → Browse Packages…** to open your `Packages/` folder, then open (or create) the `User/` folder inside it.
2. Copy `vaelshell.sublime-syntax` into `Packages/User/`:

   ```sh
   cp vaelshell.sublime-syntax \
     ~/.config/sublime-text/Packages/User/    # Linux; macOS/Windows: the Packages/User folder opened above
   ```

3. Restart Sublime Text (or just reopen the file), then open any `.vsh`/`.vash`/`.vshm` file — or use **Preferences → Settings – Syntax Specific** / the `VaelShell` entry in the syntax selector (bottom-right status bar) to confirm it is picked up. Files with a `#!/usr/bin/env vsh` first line are matched by the grammar's shebang context as well.

## Sublime Text: LSP (`vsh lsp`)

Install the **LSP** package from Package Control (**Preferences → Package Control → Install Package → LSP**), then add the server via **Preferences → Package Settings → LSP → Settings** (`LSP.sublime-settings`):

```json
{
    "clients": {
        "vaelshell-lsp": {
            "command": ["vsh", "lsp"],
            "selector": "source.vsh",
            "enabled": true
        }
    }
}
```

(If your LSP version uses the older `languages`/`initialization_options` shape, adapt the keys — the server is always `vsh` + `lsp`, scoped to `source.vsh`.) Once enabled, `vsh lsp` provides diagnostics, completions, hover, and document symbols for `.vsh`/`.vash`/`.vshm` files.

## `bat` & `delta`

`bat` loads custom syntaxes from its config dir; the rebuilt cache is also what `delta` consults for syntax highlighting when it uses bat's assets:

```sh
mkdir -p "$(bat --config-dir)/syntaxes"
cp vaelshell.sublime-syntax "$(bat --config-dir)/syntaxes/"
bat cache --build
```

Then verify with `bat --language=VaelShell demo.vsh` (or `bat demo.vsh` — the grammar's `file_extensions` already cover `vsh`/`vash`/`vshm`), and page diffs containing `.vsh` files through `delta` as usual, e.g. `git diff | delta`.
