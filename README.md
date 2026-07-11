# ProxyKit Homebrew Tap

Official Homebrew tap for the ProxyKit command-line tools.

ProxyKit CLI is the terminal companion for ProxyKit. It installs:

- `proxykit` — the CLI for automation, scripting, and controlling ProxyKit workflows.
- `proxy-engine` — the bundled headless proxy engine used by the CLI.

The desktop app is distributed separately from [proxykit.net](https://proxykit.net).

## Install

```bash
brew install getproxykit/tap/proxykit-cli
```

Homebrew will automatically tap this repository the first time you install the
formula.

If you prefer the explicit two-step form:

```bash
brew tap getproxykit/tap
brew install proxykit-cli
```

## Verify

```bash
proxykit version
```

If you already have another ProxyKit installation earlier in your `PATH`, call
the Homebrew-installed binary directly:

```bash
$(brew --prefix)/opt/proxykit-cli/bin/proxykit version
```

## Update

```bash
brew update
brew upgrade proxykit-cli
```

## Uninstall

```bash
brew uninstall proxykit-cli
```

To remove the tap too:

```bash
brew untap getproxykit/tap
```

## Release Integrity

Formula downloads are pinned to immutable versioned artifacts on
[`release.proxykit.net`](https://release.proxykit.net), for example
`v1.0.0/cli/...`, and Homebrew verifies each archive with the SHA256 checksum in
the formula before installation.

The formula in this repository is generated from ProxyKit release metadata. Do
not edit checksums by hand.

## Platforms

This tap currently provides `proxykit-cli` for:

- macOS Apple silicon (`darwin-arm64`)
- macOS Intel (`darwin-amd64`)
- Linux ARM64 (`linux-arm64`)
- Linux x64 (`linux-amd64`)

Windows users should use WinGet once the package is available:

```powershell
winget install ProxyKit.ProxyKitCLI
```

## Support

- Website: [proxykit.net](https://proxykit.net)
- Terms and license: [proxykit.net/terms#license](https://proxykit.net/terms#license)
- Issues and support: [AA-Box/ProxyKit-issues](https://github.com/AA-Box/ProxyKit-issues/issues)

ProxyKit is proprietary software. Installing and using the CLI is governed by
the ProxyKit terms.
