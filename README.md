# Timers

Timers is a local-first desktop app for focus sessions, countdowns, and reminders. It brings work sessions, breaks, and everyday timers into one window.

![Timers v0.1.0 on Windows showing a focus session, a countdown, and reminders](docs/assets/screenshots/timers-v0.1.0-windows-preview.png)

## Download

The **v0.1.0 preview** is available for Linux and Windows. It includes a Linux x64 RPM tested on Fedora and Windows x64 EXE and MSI installers. [Download the preview on GitHub Releases](https://github.com/kubasovp/timers/releases/tag/v0.1.0).

Updates are manual in the 0.1.x series. Download the newer package and install it over the existing version to preserve local data.

## Features

- Run focus sessions with separate focus and break phases.
- Start custom countdowns and save frequently used durations as presets.
- Set one-time, daily, or interval reminders.
- Hear sound alerts and recover timer state after sleep or restart.
- Keep data on the device in the desktop app's SQLite database. Timers requires no account and collects no analytics.

System notifications and basic history are planned.

## Run from source

Timers uses Tauri, Vue, and TypeScript. Use the Node.js version specified in [.nvmrc](.nvmrc) to start the browser-based development server.

```bash
npm install
npm run dev
```

For native development, install Rust and Tauri's system dependencies. Then start the desktop app.

```bash
npm run tauri:dev
```

The check command runs type checks, dependency checks, and unit tests.

```bash
npm run check
```

The architecture, roadmap, design decisions, and test plan are in the [project documentation](docs/README.md).

## License

Timers is open source under the [MIT License](LICENSE).
