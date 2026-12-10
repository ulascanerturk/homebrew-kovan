# Homebrew tap for Kovan

[Kovan](https://github.com/ulascanerturk/kovan) is a native macOS terminal for running AI coding agents with
several accounts and models. This tap installs its signed and notarized release.

```sh
brew install --cask ulascanerturk/kovan/kovan
```

The full name trusts this cask only (Homebrew's [tap trust](https://docs.brew.sh/Tap-Trust)). To use the short
name, tap and trust it first:

```sh
brew tap ulascanerturk/kovan
brew trust --cask ulascanerturk/kovan/kovan
brew install --cask kovan
```

Requires macOS 14 (Sonoma) or later on Apple Silicon.

## Updates

Kovan updates itself with Sparkle, so the cask is marked `auto_updates`: `brew upgrade` leaves it alone unless
you pass `--greedy`.

## Uninstall

First remove your profiles in Kovan's Accounts window so that Kovan takes its hooks out of your agent CLIs, then:

```sh
brew uninstall --cask kovan        # the app
brew uninstall --zap --cask kovan  # also Kovan's settings and data
```

`--zap` keeps `~/.kovan` (your agent accounts' directories) and Kovan's Keychain items.

## Maintenance

The cask is maintained in the Kovan repository (`packaging/homebrew/kovan.rb`) and copied here for each release
with `scripts/cask.sh`. Please open issues and pull requests in the
[Kovan repository](https://github.com/ulascanerturk/kovan).

## License

Apache-2.0, see [LICENSE](LICENSE).
