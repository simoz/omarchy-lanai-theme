# Lanai · Omarchy 4

A light botanical theme for Omarchy: hand-painted tropical wallpaper that looks calm and luxurious at first glance, with something watching from between the leaves.

[![Lanai wallpaper with banana leaves and frangipani](docs/previews/01-foliage.jpg)](backgrounds/01-foliage.webp)

## Backgrounds

Ten wallpapers, all 3840 × 2160. Click a preview to open the full-resolution WebP.

| | |
| --- | --- |
| [![Banana leaves](docs/previews/01-foliage.jpg)](backgrounds/01-foliage.webp)<br>Banana leaves | [![Clearing](docs/previews/02-clearing.jpg)](backgrounds/02-clearing.webp)<br>Clearing |
| [![Leaf close-up](docs/previews/03-close-up.jpg)](backgrounds/03-close-up.webp)<br>Leaf close-up | [![Faded print](docs/previews/04-faded-print.jpg)](backgrounds/04-faded-print.webp)<br>Faded print |
| [![Monstera and bougainvillea](docs/previews/05-monstera-bougainvillea.jpg)](backgrounds/05-monstera-bougainvillea.webp)<br>Monstera and bougainvillea | [![Fan palm and hibiscus](docs/previews/06-fan-palm-hibiscus.jpg)](backgrounds/06-fan-palm-hibiscus.webp)<br>Fan palm and hibiscus |
| [![Bird of paradise](docs/previews/07-strelitzia.jpg)](backgrounds/07-strelitzia.webp)<br>Bird of paradise | [![Elephant ears and anthuriums](docs/previews/08-alocasia-anthurium.jpg)](backgrounds/08-alocasia-anthurium.webp)<br>Elephant ears and anthuriums |
| [![Lotus](docs/previews/09-lotus.jpg)](backgrounds/09-lotus.webp)<br>Lotus | [![Tree fern and orchids](docs/previews/10-fern-orchids.jpg)](backgrounds/10-fern-orchids.webp)<br>Tree fern and orchids |

## Inspiration

Watercolour botanical prints and the tropical wallpapers of old resort verandas: banana leaves, monstera, palms, lotus and orchids on a warm parchment ground. The collection is a nod to the opening titles of HBO's *The White Lotus*. Every wallpaper reads as a cheerful pattern, but look closer and something is watching, wilting or crawling among the leaves. Parchment, jungle green, sage and old rose carry from the wallpapers into the interface.

<details>
<summary>What hides in each wallpaper (spoilers)</summary>

| Wallpaper | Look for |
| --- | --- |
| Banana leaves | A moth with eyespots, a green snake along a stem, a line of ants on a leaf, wilting flowers, amber eyes in the dark |
| Clearing | A scorpion, a toad among the stems, a snail and its trail, a fallen flower, ants crossing the open ground |
| Leaf close-up | A caterpillar beside its bite, a spider's shadow through the leaf, a tree frog on the midrib, a rotting bud |
| Faded print | A shed snakeskin, a chrysalis, a beetle inside a flower, wilting flowers, faint eyes |
| Monstera and bougainvillea | Eyes behind the leaf holes, a spider web, a gecko, dried bracts, a chewed leaf |
| Fan palm and hibiscus | A bat hanging from a frond, a wasp nest, a beetle inside a hibiscus, a fallen flower |
| Bird of paradise | A chameleon looking at you, ants along a leaf edge, a withered flower, a centipede |
| Elephant ears and anthuriums | A huntsman spider in the shade, a slug and its trail, a browned spathe, a frog under a leaf, insect eggs |
| Lotus | A crocodile's eyes, beetles in the seed pods, fallen petals, a spider web |
| Tree fern and orchids | An orchid mantis, a snake coiled like a fiddlehead, wasps in the orchids, dried orchids |

</details>

## Installation

Run this command on your Omarchy 4 machine:

```sh
omarchy theme install lanai
```

Installing by name comes from the Omarchy theme marketplace, which installs only the files Omarchy reads; the shell then takes its colors from `colors.toml`. For the full shell styling in `shell.toml` (sage selection, old-rose borders, a lighter bar), install from the repository instead:

```sh
omarchy theme install https://github.com/simoz/omarchy-lanai-theme
```

To switch back, select your previous theme from Omarchy's theme menu.

## Shell

Parchment surfaces, jungle-green text and old-rose borders carry through the bar, menus, launcher, notifications and authentication dialogs. Selected rows use a solid sage background. The bar sets near-black green text on light parchment; with a clear bar, Omarchy tints the mist behind the bar with that parchment, so the numbers stay readable over the busiest leaves. `shell.toml` defines the appearance; personal shell settings take precedence.

## Desktop previews

Captured live on **Omarchy 4.6.0**: the overview uses Banana leaves, the other screenshots Fan palm and hibiscus. Click a screenshot to open it at full size.

[![Lanai with a git diff, Neovim and the terminal palette](docs/screenshots/hero.webp)](docs/screenshots/hero.webp)

| Desktop | Terminal |
| --- | --- |
| [![Lanai desktop with Fan palm and hibiscus](docs/screenshots/desktop.webp)](docs/screenshots/desktop.webp) | [![Lanai terminal palette](docs/screenshots/terminal.webp)](docs/screenshots/terminal.webp) |
| **Omarchy menu** | |
| [![Lanai Omarchy menu](docs/screenshots/menu.webp)](docs/screenshots/menu.webp) | |

## Palette

![Lanai palette](docs/palette.svg)

| Role | Color |
| --- | --- |
| Parchment background | `#F1E7CF` |
| Sand surfaces | `#E3D4B3` |
| Bar parchment | `#F7F0DE` |
| Jungle-green text | `#1A2917` |
| Old-rose accent | `#943D57` |
| Leaf green | `#3F6326` |
| Sage selection | `#D5DEC0` |
| Secondary text | `#3E4A2B` |

`colors.toml` contains the complete palette, including bright terminal variants. `icons.theme` selects `Yaru-sage`.

Opaque-color contrast: primary text 12.43:1 on the background; primary text 10.95:1 on selection; secondary text 6.46:1 on sand surfaces. The bar uses near-black green text (`#14200F`) on light parchment (`#F7F0DE`), which also tints the mist Omarchy lays behind a clear bar. Every text and terminal color exceeds 4.5:1 on all background surfaces.

## Compatibility

The theme uses the Omarchy 4 central palette format. Omarchy generates application configurations from its [official templates](https://github.com/omacom/omarchy/tree/quattro/default/themed); `shell.toml` customizes the shared shell surfaces.

## Image credits

Artwork created for Lanai with OpenAI image generation (`gpt-image-2`). Wallpapers are 3840 × 2160, with no post-generation upscaling; gallery previews are reduced copies. Desktop screenshots were captured in a running Omarchy session. The [prompt for each wallpaper](docs/prompts/README.md) is included.

## License

See the [MIT License](LICENSE).
