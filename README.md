# Homebrew Glassblade

Homebrew tap for [Glassblade](https://github.com/heliophane/glassblade), a native macOS Matrix client for Apple silicon Macs running macOS 26 (Tahoe) or newer.

## Install

```sh
brew install --cask heliophane/glassblade/glassblade
```

Or tap first:

```sh
brew tap heliophane/glassblade
brew install --cask glassblade
```

## First launch

Glassblade is ad hoc signed and not notarized with Apple. On first launch macOS refuses to open it: choose **Done**, then open **System Settings › Privacy & Security** and click **Open Anyway** next to Glassblade.

## Upgrade & Uninstall

```sh
brew upgrade --cask glassblade
brew uninstall --cask glassblade
```

Add `--zap` to `brew uninstall` to also remove Glassblade's local Application Support, Preferences, and Saved Application State directories (Keychain entries under `dev.glassblade.matrix` are preserved).
