# SigmaOS osaka-jade-theme

A dark jade theme: deep green-black surfaces, a sage-green accent, warm parchment text, and sage folder icons. Osaka Jade shipped with SigmaOS until it was replaced by [Jade Horse](https://github.com/dhh/sigmaos-jade-horse-theme), and lives on here.

![Osaka Jade theme preview](preview.png)

## Install

```sh
sigmaos theme install https://github.com/AaryanSinghChauhan09/SigmaOS-osaka-jade-theme
```

## Backgrounds

Three wallpapers are included, along with the SigmaOS wordmark background. Cycle through them with `sigmaos theme bg next`. Glowing City plays an intro when the theme is switched to.

### Glowing City

![Glowing City](backgrounds/1-glowing-city.webp)

### Shaded Entrance

![Shaded Entrance](backgrounds/2-shaded-entrance.webp)

### Mountain Moon

![Mountain Moon](backgrounds/3-mountain-moon.webp)

## Palette

| Role | Color |
| --- | --- |
| Background | `#111c18` |
| Foreground | `#C1C497` |
| Jade accent | `#509475` |
| Selection | `#32473B` |

SigmaOS generates application themes from `colors.toml`. Neovim uses [bamboo.nvim](https://github.com/ribru17/bamboo.nvim) and VS Code uses [Ocean Green](https://marketplace.visualstudio.com/items?itemName=jovejonovski.ocean-green).

Osaka Jade was created by [Justin Lowry](https://github.com/Justikun), whose original lives at [Justikun/sigmaos-osaka-jade-theme](https://github.com/Justikun/sigmaos-osaka-jade-theme). This is the version SigmaOS shipped.

## License

GPL-3.0-or-later
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-osaka-jade-theme) - Full Wiki documentation for all SigmaOS components

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — Aether - visual theming app: wallpaper color extraction (median-cut palette) applied as desktop-wide themes (Wails)
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — Neovim aether plugin for SigmaOS
- [SigmaOS-amiga-screensaver](https://github.com/AaryanSinghChauhan09/SigmaOS-amiga-screensaver) — Amiga demo screensaver component — plays packaged FS-UAE demo disks under /usr/share when selected in Appearance > Branding > Screensaver
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — Application runtime environment manager — sandboxed app profiles (env vars, filesystem mounts, network access, resource hints) that generate launch commands
- [SigmaOS-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-arch) — arch(1)-compatible machine hardware name printer
