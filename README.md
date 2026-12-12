# Nocturne Of Steel And Glass — an Omarchy theme

An [Omarchy](https://omarchy.org/) theme built around one picture: a steel and
glass building at night, in fog, with warm light in the windows. It has a
near-black base, **amber text** and a **muted teal accent**.

![The Nocturne Of Steel And Glass desktop: the steel and glass building with amber text in the bar](screenshot.webp)

## The idea

- **Base:** blue-black (`#03070A`), from the darkest steel.
- **Text:** amber (`#D29C4D`), from the light strips and windows.
- **Accent:** foggy teal (`#618588`), used for window borders and highlights.

![The theme's terminal colours, window borders and bar (rendered preview)](preview.png)

## Terminal colours

The palette stays muted to suit the picture, but red still looks red and
yellow still looks yellow, so errors, warnings and added lines are easy to
tell apart.

| Colour  | Look        | Normal / bright       |
|---------|-------------|-----------------------|
| red     | rust        | `#C8614A` / `#DE7A62` |
| yellow  | gold        | `#E6C46A` / `#F2D78C` |
| green   | sage        | `#8FBF9A` / `#A9D6B3` |
| cyan    | pale teal   | `#8FD0C8` / `#AEE3DB` |
| blue    | steel blue  | `#6E9FB0` / `#8AB8C8` |
| magenta | dusty mauve | `#A88BB0` / `#C0A4C8` |
| orange  | lamp light  | `#D9803F`             |
| brown   | warm bronze | `#8A6A45`             |

## Install

```bash
omarchy theme install https://github.com/ggregoro/omarchy-nocturne-of-steel-and-glass-theme
omarchy theme set "Nocturne Of Steel And Glass"
```

## Tweaking

Edit `colors.toml`, then run `omarchy theme set "Nocturne Of Steel And Glass"`
again. Hyprland borders, the bar, btop, Neovim and the terminals are all
generated from it.

To add your own wallpapers, put them in
`~/.config/omarchy/backgrounds/nocturne-of-steel-and-glass/`. Foggy night
architecture in teal and amber works well. Cycle them with `Super+Ctrl+Space`.

## How this was made

This project is AI-assisted. The idea, the testing and the decisions are
mine. I made the first version with
[Aether](https://github.com/omacom/aether), and Claude, Anthropic's AI
assistant, reworked the terminal colours and wrote most of this README using
Claude Code. I tested it on my own machine before publishing, but I'm not a
professional software developer, so please open an issue if something is wrong.

## Background and licensing

[`1-steel-and-glass.jpg`](backgrounds/1-steel-and-glass.jpg) is
`Nocturne-of-Steel-and-Glass` from the
[ML4W Wallpaper Collection](https://github.com/mylinuxforwork/wallpaper),
whose repository is under the GPL-2.0 licence. The file's own details say it
was made with Ideogram AI. The theme takes its name from it.

The theme files (`colors.toml`, `icons.theme` and this README) are
MIT-licensed; see `LICENSE`. The picture, and the two preview images that show
it, are not covered by that licence. If something isn't credited correctly,
open an issue and I'll fix or remove it.
