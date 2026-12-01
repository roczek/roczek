# Hi, I'm Antoni 👋

I'm learning software development in Warsaw and building JavaScript/TypeScript
desktop projects and plugins for ZSB Hub.

## My projects

### [Neon Casino](https://github.com/roczek/neon-casino)

A desktop side project built with **Electron, React, TypeScript, and SQLite**.
It has 20 virtual game rooms, interactive Blackjack and Mines, animated Plinko,
a persistent play journal, and a match-odds simulation calculator.
All play uses fictional Coins.

[Source and setup](https://github.com/roczek/neon-casino)

### [Fingerprint Diagnostic](https://github.com/roczek/zsb-fingerprint-diagnostic)

My original plugin for comparing browser fingerprint components across temporary Electron sessions. It reports which components differ when settings such as CPU count, memory, language, and screen size change.

Published as an experimental prototype with Node regression tests and real
Electron fixtures for renderer behavior, session cleanup, and baseline
persistence across a process restart.
[How the tests work](https://github.com/roczek/zsb-fingerprint-diagnostic/blob/main/docs/TESTING.md)

[Source](https://github.com/roczek/zsb-fingerprint-diagnostic) · [Downloads](https://github.com/roczek/zsb-fingerprint-diagnostic/releases)

### [Routed Account Setup](https://github.com/roczek/zsb-account-setup)

I'm continuing development of a plugin that opens account setup through a selected Hub network route and imports the account into Hub.

Originally created by [rowkav09](https://github.com/rowkav09). My work builds on version **1.6.0**, with the original author's permission to take over development.

Recent work includes fixing profile decoding on newer sandboxed Electron
runtimes and making the renderer and dialog integration suites reproducible.
[Changes](https://github.com/roczek/zsb-account-setup/blob/main/CHANGELOG.md)

[Source](https://github.com/roczek/zsb-account-setup) · [Downloads](https://github.com/roczek/zsb-account-setup/releases)

### [Auto Grind](https://github.com/roczek/zsb-auto-grind)

I'm continuing development of a Case Clicker Online plugin with configurable leveling plans, saved progress, and Hub compatibility checks.

Originally created by [rowkav09](https://github.com/rowkav09). My work builds on version **1.0.0**, with the original author's permission to take over development.

[Source](https://github.com/roczek/zsb-auto-grind) · [Downloads](https://github.com/roczek/zsb-auto-grind/releases)

## Contributing

Reproducible bug reports, documentation improvements, and focused pull requests
are welcome. Each repository includes setup instructions, a contribution guide,
and automated checks. The plugins are early community builds; offline tests
are separate from validation against the live service.

ZSB Hub is currently in closed beta. You can still run the offline tests and
contribute to these public plugins without Hub access.
See the [beta testing and contributor guide](BETA-TESTING.md).

## What I'm learning

- JavaScript, TypeScript, React, and Electron development
- Debugging integrations and handling compatibility changes
- Regression testing and writing useful documentation
