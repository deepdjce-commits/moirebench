# Third-party credits

moirebench 1.0.0 embeds **no third-party code, fonts, images or data**.

- All JavaScript (engine, UI, shaders), CSS and the SVG logo were written for this project.
- The interface uses the system monospace font stack (`ui-monospace, SF Mono, Menlo, Consolas, DejaVu Sans Mono, Liberation Mono, monospace`). No font files are bundled or loaded.
- Algorithms used are standard published techniques, implemented from their public descriptions: Floyd–Steinberg and Atkinson error diffusion, Sierra Lite diffusion, Bayer ordered dithering, Sobel/Prewitt/Laplacian kernels, three-pass box-blur approximation of a Gaussian, and an integer hash for seeded noise.
- The build helper (`build.py`) uses only the Python 3 standard library.
- The test scripts (`test/`) are development-only and use Playwright (Apache-2.0) and Pillow (HPND); neither ships in the HTML file.

If a dependency is ever embedded, add its name, exact version, source URL and full licence text here and keep the notice in the shipped HTML.

## Clipper (JavaScript port, Angus Johnson) 
Bundled inside `liquid-type.html`. Boost Software License 1.0 (http://www.boost.org/LICENSE_1_0.txt). Copyright Angus Johnson.
