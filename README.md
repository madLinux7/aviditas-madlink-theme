# Aviditas Theme for madLink

🗿 One of the three theme pillars of [madLink](https://github.com/madLinux7/madlink):
- [Aviditas](https://github.com/madLinux7/aviditas-madlink-theme)
- [Humilis](https://github.com/madLinux7/humilis-madlink-theme)
- [Aura](https://github.com/madLinux7/aura-madlink-theme)

Aviditas presents links as a tile grid below a large profile hero. Scrolling darkens the hero and reveals a compact sticky header. Geist typography as default and the dark accent suit image-led pages.

## Installation and compatibility

Aviditas is a required core theme. madlink installs it from the exact commit listed in the [theme catalog](https://github.com/madLinux7/madlink-themes) when it is missing. Startup preserves existing files; the theme cannot be uninstalled through management. Page assignments and saved design values are not part of this package.

The manifest declares `theme_version = 1`, `contract_version = 1` and `madlink_min_version = "0.1.0"`. The slug `aviditas` is the CSS and JavaScript prefix. Canonical repository: https://github.com/madLinux7/aviditas-madlink-theme.

## Publishing

Submit the exact source commit and its positive integer `theme_version` to the catalog. madlink downloads that commit archive; no release asset or repository build script is required. A changed published package needs a new theme version. An Official origin and a Verified package are separate: Verified requires the complete installed inventory to match the catalog commit.

## License

AGPL-3.0-or-later, including inherited madlink source. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Fonts are supplied by madlink and retain their separate license notices there.
