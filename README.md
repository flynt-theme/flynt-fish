# Flynt for Fish

Warm tones. Zero visual noise. - [Flynt](https://flynt-theme.github.io/flynt) for [Fish](https://fishshell.com).


![Flynt dark and light](assets/screenshot.png)
## Install

### With Fisher (recommended)

Install with [Fisher](https://github.com/jorgebucaran/fisher):

```fish
fisher install flynt-theme/flynt-fish
```

Activate the dark or light variant:

```fish
fish_config theme save "flynt-dark"
```

Or for the light variant:

```fish
fish_config theme save "flynt-light"
```

To preview a variant in the current session without saving:

```fish
fish_config theme choose "flynt-dark"
```

### Manual

Copy the theme files into your Fish themes directory:

```sh
mkdir -p ~/.config/fish/themes
cp themes/flynt-dark.theme ~/.config/fish/themes/
cp themes/flynt-light.theme ~/.config/fish/themes/
```

Then activate a variant in Fish:

```fish
fish_config theme save "flynt-dark"
```

## Building from source

Themes are generated from [`theme.theme.tmpl`](theme.theme.tmpl) using [strike](https://github.com/flynt-theme/strike).

```sh
brew tap flynt-theme/tap && brew install strike
strike build theme.theme.tmpl --out themes
```

## License

MIT - [Flynt Theme](https://github.com/flynt-theme)
