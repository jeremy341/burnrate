# Burnrate

Burnrate shows how much of your coding-agent quota is left, when it resets, and where your tokens and estimated spend went. It's a local desktop app with a browser mode for running the same dashboard without the desktop shell.

## What it tracks

- **Limits:** live usage windows and balances for providers that expose them. Connect supported agent logins, such as Claude Code and Codex, or paste a key for a supported provider. The Providers screen shows how each service connects and whether the data is stale or unavailable.
- **Cost and tokens:** usage from supported local transcripts, including Claude Code, Codex and OpenCode. Cost depends on available logs and model prices, so treat it as an estimate, not an invoice.
- **Budgets and alerts:** set thresholds for supported providers. Some providers have transcript-based usage or local budgets but no live limits API.

The [provider guide](docs/PROVIDER-DEFINITIONS.md) distinguishes built-in, experimental, and unsupported integrations. It also shows how to add a custom API-key provider with a TOML definition.

## Run from source

Use Node.js 22.12 or later, pnpm, and Rust/Cargo. Install the relevant [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) if you want the desktop window.

```sh
pnpm install --frozen-lockfile
pnpm dev:desktop
```

To build installers, use `pnpm build:desktop`. See [desktop and packaging notes](docs/DESKTOP.md) for platform requirements, bundled resources, and what has been tested.

### Browser mode

```sh
pnpm build
pnpm build:server
```

On Windows, run `pnpm start`. On Linux, run `./server-rs/target/release/burnrate-server`. Open <http://127.0.0.1:13790/>. The listener binds to loopback. Use `BURNRATE_PORT` to change the port.

## Data and privacy

The app reads supported transcripts locally and stores settings and encrypted API keys in its local data directory. It does contact configured providers to fetch limits and balances, and optional services such as alert destinations when configured. The port and data directory can be overridden with `BURNRATE_PORT` and `BURNRATE_DATA`. Desktop installs use a per-user data directory; a source checkout defaults to `data/`. The key file is stored beside the encrypted credentials, so protect both files from other processes and shared backups. Don't commit your data directory.

## Code and checks

- `src/`: React dashboard and settings.
- `server-rs/`: Rust server, transcript readers, provider definitions, pricing, and notifications.
- `src-tauri/`: Desktop shell. `cli/` contains the separate command-line client.

Run `pnpm typecheck`, `pnpm test`, and `cargo test --manifest-path server-rs/Cargo.toml`. Read the [design guide](DESIGN.md), [provider contracts](docs/CONTRACTS.md), or [performance notes](docs/PERFORMANCE.md) before changing those areas.

## License

[MIT](LICENSE). Burnrate contains code and design derived from T3 Code under MIT; see [NOTICE](NOTICE) for attribution and the derived parts. Burnrate is independent and is not affiliated with T3 Tools Inc.
