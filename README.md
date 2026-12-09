# img2ascii

Convert images into colored ASCII art for the terminal, or export them as HTML, ANSI text, plain text, or PNG.

![ASCII art preview](Preview%20image%20.png)

## Install

Python 3.10 or newer is required. Install Pillow and NumPy with:

    python3 -m pip install -r requirements.txt

Or create an isolated environment:

    python3 -m venv .venv
    . .venv/bin/activate
    python -m pip install -r requirements.txt

The converter works locally and does not access the network at runtime.

## Use

Run without arguments for the interactive prompts:

    python3 main.py

Convert and save a file:

    python3 main.py photo.jpg --rows 60 --output result.html
    python3 main.py photo.jpg --width 100 --bg-color white --output result.png

Print a preview without writing a file. Piped output is plain text automatically:

    python3 main.py photo.jpg --rows 60 --preview-only
    python3 main.py photo.jpg --rows 60 --preview-only --no-color
    python3 main.py photo.jpg --rows 60 --preview-only | less

## Options

| Flag | Description |
| --- | --- |
| image | Optional image path. Omit it to start interactive mode. |
| --rows N / --width N | Set output height or width in terminal characters. Mutually exclusive. Default: 80 rows. |
| --output PATH | Output path. .html/.htm, .ansi/.ans, .png, and other suffixes select HTML, ANSI, PNG, and plain text respectively. Default: ascii_output.html. |
| --preview-only | Print the conversion without creating an output file or a save message. |
| --no-color | Print the terminal preview without ANSI color. File exports keep their selected format and color. |
| --invert / --no-invert | Control brightness mapping. Inversion is enabled by default for dark terminal backgrounds. |
| --dots | Use dots for foreground shading. Transparent cells and guessed opaque edge backgrounds are still cleared unless --keep-background is set. |
| --braille | Pack 2 by 4 image pixels into each Unicode Braille character. Cannot be combined with --dots. |
| --dither | Apply an 8 by 8 Bayer ordered-dither pattern before mapping brightness. Off by default. |
| --ramp TEXT | Custom characters from darkest to brightest. |
| --bg-color spaces\|black\|white | Composite transparent pixels over black or white and set the background treatment. Default: spaces. |
| --keep-background | Disable heuristic cleanup of opaque edge regions. Transparency is still handled. |
| --no-contrast-stretch | Disable automatic brightness stretching. |
| --aspect-correction N | Terminal character aspect correction. Default: 0.5. Must be finite and greater than zero. |
| --force | Replace an existing output file. Never permits replacing the source image itself. |

Image commands return a nonzero exit status and explain errors on standard error when the input, conversion settings, or output cannot be used. The output grid is limited to one million cells to keep accidental huge resizes bounded.

## Rendering notes

EXIF orientation is applied before recommendations and rendering. Transparent image pixels retain their alpha mask for cleanup after compositing. Opaque edge cleanup is a heuristic based on colors sampled at the image corners; use --keep-background when those corners belong to the artwork.

Braille uses a 2 by 4 pixel footprint per terminal character. The 2x4 pixel geometry is used to size the rendered grid. Ordered dithering changes local brightness thresholds to show more tonal texture; it can also make flat areas look grainier.

PNG export rasterizes the colored monospace grid with a locally installed monospace font. The converter checks common DejaVu Sans Mono, Courier New, and Consolas font locations, then falls back to Pillow's built-in font. No font files are bundled. Braille cells are drawn as dots directly. Other custom Unicode ramp glyphs still depend on the selected font and may be substituted or displayed as missing-glyph boxes. HTML, ANSI, and text exports preserve their original character content.

## License

MIT
