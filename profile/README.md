<p align="center">
  <a href="https://lexiploy.com"><img src="banner.svg" alt="Lexiploy: Translate. Review. Deploy." width="100%"></a>
</p>

**Lexiploy** keeps the interface strings of your app in one place: push i18next JSON from the repository, review and
translate, publish a version and serve it from a CDN, or pull it back as Android, iOS, Flutter and gettext files.

[Website](https://lexiploy.com) · [Integration guide](https://lexiploy.com/integrate.md) · [Support](mailto:support@lexiploy.com)

### Get the CLI

```sh
curl -fsSL https://lexiploy.com/install.sh | sh     # macOS, Linux
brew install lexiploy-dev/tap/lexiploy              # Homebrew
npm install -g lexiploy                             # npm
irm https://lexiploy.com/install.ps1 | iex           # Windows
```

### Open source

| Repository | What it is |
|---|---|
| [cli](https://github.com/lexiploy-dev/cli) | The `lexiploy` command and its MCP server for AI agents (Rust, one small binary) |
| [setup](https://github.com/lexiploy-dev/setup) | GitHub Action: `uses: lexiploy-dev/setup@v1` |
| [client-js](https://github.com/lexiploy-dev/client-js) | `@lexiploy/client`: i18next backend with cache, ETag and offline fallback |
| [client-php](https://github.com/lexiploy-dev/client-php) | PHP client for plain PHP, WordPress and Laravel |
| [godot-plugin](https://github.com/lexiploy-dev/godot-plugin) | Godot 4 addon: bundled translations plus over-the-air updates |
| [homebrew-tap](https://github.com/lexiploy-dev/homebrew-tap) · [scoop-bucket](https://github.com/lexiploy-dev/scoop-bucket) | Package manager channels for the CLI |

Everything here is MIT licensed. Lexiploy is an [ASDAT](https://asdat.dev) product.
