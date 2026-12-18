# Neon Shan Shui

An endless, procedurally generated future skyline for the browser. Every seed is a different city.

![The city, with the sign of My things with AI](screenshots/title.jpg)

*Shan shui* means "mountain, water": the classical Chinese landscape painting. Here the towers are the mountains, and the city is flooded so there is water to reflect the neon.

| Sahel, dust | East Asia, rain | Gothic & Deco, black and white |
|---|---|---|
| ![](screenshots/sahel-dust.jpg) | ![](screenshots/east-rain.jpg) | ![](screenshots/gothic-bw.jpg) |

## Try it

Download `index.html` and open it. It is one file with no dependencies and no build step.

Drag, scroll or use the arrow keys to travel. Type any word as a seed to get its city. The project billboards are clickable.

## Options

The controls on the page also work as URL parameters, so any view can be shared or embedded:

| Parameter | Values |
|---|---|
| `seed` | any word |
| `culture` | `mega`, `east`, `west`, `sahel`, `islam`, `south`, `meso`, `mix` |
| `mood` | `rain`, `dust`, `snow` |
| `tone` | colour shift, `-180` to `180` |
| `bw` | `1` for black and white (`tone` then tints it) |
| `x` | position in the city |
| `signs` | `0` removes the title sign and the project billboards |
| `ui` | `0` hides the controls |

Example: `index.html?seed=milano&culture=sahel&mood=dust&ui=0`

## How it works

- The world has five parallax layers, cut into chunks. A chunk depends only on the seed, the layer and its position, so a seed gives the same city whatever route you take.
- Low-frequency noise makes districts: clusters of towers, then low areas you can see through. Lit windows follow 2D noise, so occupied floors form groups.
- Buildings are painted once per chunk. Lights, screens, traffic, water and weather are redrawn every frame on a 2D canvas.
- Resolution drops automatically on slow computers, and animation is reduced if the system asks for less motion.

The building styles borrow from real architectural traditions. The writing on the signs is randomly generated and is not meant to say anything.

## The billboards

On [mythingsai.com](https://www.mythingsai.com/) the page reads the project cards from the home page, so new projects appear by themselves. Browsers do not allow that from other addresses, where a snapshot stored in the file is shown instead.

To use the city without them, add `?signs=0`.

## Credits

- Inspired by [{Shan, Shui}*](https://github.com/LingDong-/shan-shui-inf) by Lingdong Huang. The code here was written from scratch.
- Idea and direction by Alessandro Devigili, code written with Claude (Anthropic).
- Fonts embedded in the page: [UnifrakturMaguntia](licenses/UnifrakturMaguntia-OFL.txt) and [IBM Plex Mono](licenses/IBMPlexMono-OFL.txt), both under the SIL Open Font License 1.1.

## See also

[BAIeaux](https://github.com/AleDevi/baieaux), an endless embroidery after the Bayeux Tapestry, made in the same way.

## License

The code is released under the [GNU General Public License v3.0](LICENSE). The "My things with AI" logo and the project images are not covered by it.
