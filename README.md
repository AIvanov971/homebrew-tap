# AIvanov971's Homebrew tap

```bash
brew tap aivanov971/tap
brew trust aivanov971/tap        # Homebrew 7 asks you to trust a tap once
brew install --cask aivanov971/tap/notchdeck
```

| Cask | App |
|---|---|
| `notchdeck` | [NotchDeck](https://github.com/AIvanov971/NotchDeck): an open-source home for the MacBook notch (music, calendar, file shelf, timer, macros). |

NotchDeck updates itself after installing. The cask here is updated automatically when a
new version is released (`.github/workflows/distribute.yml` in the NotchDeck repository),
so please open issues there rather than here.
