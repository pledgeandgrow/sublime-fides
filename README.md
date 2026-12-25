# sublime-fides

Sublime Text syntax highlighting and LSP client configuration for
[Fides](https://github.com/pledgeandgrow/fid) (`.fd`), a self-hosted
systems programming language.

The canonical editor configs live in the fid monorepo under
[`editors/sublime`](https://github.com/pledgeandgrow/fid/tree/main/editors/sublime);
this repository exists so the package can be submitted to
[Package Control](https://packagecontrol.io).

## Contents

- `Fides.sublime-syntax` — syntax definition (scope `source.fides`)
- `Comments.tmPreferences` — `//` and `/* */` comment toggling
- `Indentation Rules.tmPreferences` — bracket-aware indentation
- `LSP-fides.sublime-settings` — reference config for the
  [LSP](https://packagecontrol.io/packages/LSP) package

## Install

Via Package Control (once listed): `Package Control: Install Package` →
`sublime-fides`.

Or clone into your Packages directory:

```sh
git clone https://github.com/pledgeandgrow/sublime-fides \
  "$HOME/.config/sublime-text/Packages/sublime-fides"
```

## Language server

Install `fid` (`curl -fsSL https://fid-lang.org/install.sh | sh`), then
merge the `clients` object from `LSP-fides.sublime-settings` into
**Preferences → Package Settings → LSP → Settings**.

## License

MIT
