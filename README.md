# zerx-lab/homebrew-tap

Homebrew tap for [FluxDown](https://fluxdown.com/).

```sh
brew trust zerx-lab/tap   # newer Homebrew requires trusting third-party taps
brew install --cask zerx-lab/tap/fluxdown
```

`Casks/fluxdown.rb` is updated automatically by the FluxDown release pipeline
(`.github/workflows/release.yml`, job `bump-homebrew`) for every stable release
that ships the desktop app. Do not edit it by hand.
