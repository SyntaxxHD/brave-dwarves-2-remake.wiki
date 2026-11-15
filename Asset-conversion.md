# Asset conversion

The original files are useful references, but loading thousands of old image files individually would be awkward in a browser. The conversion step keeps the content and writes formats that the new engine can load directly.

## Regenerating the assets

Use Node.js 24, install the project dependencies and make FFmpeg available on your PATH. FFmpeg needs its Opus encoder for the music conversion.

The converter expects the extracted original data at:

```text
brave-dwarves-2-deluxe-original-game/Data/
```

Then run:

```sh
npm run assets
```

This replaces `public/assets` before writing the new output. The original installation is ignored by Git. Ghidra is not needed to run the converter, and this command does not extract the resource archive for you.

## Graphics, scripts and levels

The pipeline has its own BMP decoder for the original sprite formats and uses Sharp for image processing. Magenta colour keys become transparency. JPEG scenery can have a separate alpha-mask image, which is combined with the colour image.

Related sprites are packed into WebP texture atlases. Padding and copied edge pixels help prevent neighbouring sprites from bleeding into one another when sampled. Pictures that need separate handling remain individual WebP files. FFmpeg is also used to decode PCX images during conversion.

The text parsers preserve the game's script structure and Windows-style INI sections as JSON. Binary level records become one JSON file per episode. The output also includes fonts, copied sound effects and a manifest that maps original resource names to their converted files.

The runtime can therefore ask for an original name without needing to know the physical atlas page or generated filename.

## Music

MO3 and IT files are tracker modules. They contain musical patterns and samples rather than a finished waveform. Simply treating them as ordinary audio files would not work.

The converter uses libopenmpt through the `chiptune3` package to render stereo audio at 48 kHz. It uses linear interpolation and reads the module's restart position to establish the loop. An additional pass provides the repeating section, with a short crossfade at the intro splice when needed.

FFmpeg encodes the result as Ogg Opus at 96 kbps. Loop start and end times are stored in the manifest and applied by Web Audio. This avoids shipping a tracker player in the game, though it is not proof that the mix sounds identical to the original BASS playback.

At the latest checkpoint, the converted assets occupy about 75 MB. Most of that is audio. The browser loads the selected episode's resources as needed rather than downloading every episode and music track at startup.
