# File Layout Specification

## Storage

Besprited project files use the `.besprited` or `.bs` file extension. The file format is based on OpenRaster file format specification.
The data is stored in a [ZIP](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT) archive.

**Technical note:** ZIP archives can use a different compression method for each file. Only *DEFLATE* (method `8`) and *STORE* (method `0`) should be used for Besprited project files.
File names within a Besprited *ZIP archive* are case-sensitive and must be UTF-8 encoded.
> If you write non-ASCII file names, note that the ZIP format has a UTF-8 flag for each file name. Make sure this flag is set; otherwise the name might be decoded as CP437. Note also that the ZIP format has a 64-bit extension (ZIP64), which must be enabled to write files larger than 4 GB.

The archive contains a number of standard files and subdirectories, some required and some optional:

```
example.besprited  [considered as a folder-like object]
 ├ mimetype
 ├ meta.json
 ├ stack.xml
 ├ animation.json
 ├ data/
 │  ├ [image data files referenced by stack.xml and animation.json]
 │  └ [other data files, indexed elsewhere]
 ├ Thumbnails/
 │  └ thumbnail.png
 └ mergedimage.png
```

## Required files

### `mimetype`

The first file in the archive must be called `mimetype`, without a file name extension. It must be *STORED* (uncompressed). This file must contain the string `image/vnd.veritaware.besprited`, with no whitespace or trailing newline.

### `stack.xml`

This is the UTF-8 encoded [Layers Stack](01_layers-stack.md) XML file.

### `meta.json`

The UTF-8 encoded [Metadata](02_metadata.md) file, holding properties that are set once per project.

### `animation.json`

The UTF-8 encoded [Animation Data](03_animation.md) file, holding frames, cels, frame tags and palettes.

### `data/`

This directory is, by convention, where data files are stored. Files must be referenced in `stack.xml` or `animation.json` by their full path relative to the archive root, e.g. `data/layer2.png`.

All files in this directory should be referenced from somewhere. Well-known file name extensions (like `.png`) should be lower case.

### `Thumbnails/thumbnail.png`

A Besprited file must have a `thumbnail.png` so that file browsers can display a preview efficiently. It must be a non-interlaced PNG with 8 bits per channel of at most 256×256 pixels. It should be as big as possible without changing the aspect ratio. Upscaling is permitted only by integer factors using the nearest-neighbor method. Any aspect ratio is permitted. It should not contain any border or decoration.

The thumbnail file must not be referenced in any `.xml` file.

### `mergedimage.png`

A Besprited file must have a `mergedimage.png` to accommodate viewer software. It must contain the final rendered image of the first frame without any border or decoration. This file must be a PNG file with 8 or 16 bits per channel.

## Optional Files

### `pref.ini`

An embedded per-project preferences file containing application settings for the project, such as the editor's checkerboard size and colors, grid settings, symmetry axis positions and tiled mode preview settings. It is compatible with the INI format currently used by the application.

**TBD:** Create the Besprited INI file format spec and link it here.

### `palette.png` or `palette.gpl`

Either an indexed-color PNG or a [GIMP Palette Format Version 2](https://developer.gimp.org/core/standards/gpl/) file containing the color palette used by the project. It is a convenience copy of the first palette for other tools; the authoritative palettes are stored in [`animation.json`](03_animation.md#palettes).

### `extra/`

A directory containing files and subdirectories used by custom user extension scripts.

### ~~`history.*`~~

**TBD:** Determine how Besprited stores undo history in memory, how to serialize it into the file, and which file extension to use.
This would make it possible to resume an editing session later without losing anything.
