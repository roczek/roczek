# Testing and contributing to the ZSB Hub plugins

ZSB Hub is currently in closed beta. Existing participants can test the plugins
in Hub; anyone can review the public source and run the offline suites.
Arrange beta access with the Hub organizer.

## Choose a project

| Project | Preview | Report a result or bug |
| --- | --- | --- |
| [Fingerprint Diagnostic](https://github.com/roczek/zsb-fingerprint-diagnostic) | [Downloads](https://github.com/roczek/zsb-fingerprint-diagnostic/releases) | [Report](https://github.com/roczek/zsb-fingerprint-diagnostic/issues/new?template=bug_report.yml) |
| [Routed Account Setup](https://github.com/roczek/zsb-account-setup) | [Downloads](https://github.com/roczek/zsb-account-setup/releases) | [Report](https://github.com/roczek/zsb-account-setup/issues/new?template=bug_report.yml) |
| [Auto Grind](https://github.com/roczek/zsb-auto-grind) | [Downloads](https://github.com/roczek/zsb-auto-grind/releases) | [Report](https://github.com/roczek/zsb-auto-grind/issues/new?template=bug_report.yml) |

Hub installers and installation instructions are in the
[Hub download repository](https://github.com/GothGirlZSB/zsb-hub-releases).
Each plugin's README describes its own installation and compatibility limits.

## Without beta access

Install Node.js 22+ and Git, then clone the project you want to work on.
For example:

```sh
git clone https://github.com/roczek/zsb-fingerprint-diagnostic.git
cd zsb-fingerprint-diagnostic
npm run check
npm test
```

The fast tests in all three projects use synthetic data and mocked host
interfaces. They need no Hub installation or game account.

Fingerprint Diagnostic and Routed Account Setup also have real Electron
integration suites using local fixtures:

```sh
npm ci
npm run test:electron
```

Fingerprint Diagnostic supports Windows and Linux integration testing;
headless Linux needs Xvfb and a working Chromium sandbox. Routed Account
Setup's documented integration environment is Windows. See each repository's
README for details.

Useful contributions include a reproducible failing test, a fix for a verified
bug, clearer setup instructions, or fixture coverage for a changed interface.
Each project has a CONTRIBUTING.md with the commands to run before a pull request.

## For existing beta participants

Use the named ZIP asset from the project's release page and follow its README.
Record the exact plugin, Hub, Electron, and operating-system versions.

- **Auto Grind:** report whether the compatibility check passes and whether
  previewing a plan produces the expected case, budget, and skill information.
- **Routed Account Setup:** report the compatibility result and whether the
  local nickname/email dialogs initialize, validate inputs, and save selections
  as documented.
- **Fingerprint Diagnostic:** report baseline repeatability, component names,
  and error categories. State explicitly whether you restarted Hub when testing
  restart stability.

For each report, include steps, expected behavior, actual behavior, and whether
the result repeats. Successful compatibility reports are useful too.
Use example account details; omit credentials, raw visitor IDs, and private
baseline data.

A passing fixture test and a successful live beta test are different evidence.
Describe which one you actually ran.
