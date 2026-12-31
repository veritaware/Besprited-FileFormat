# Animation Data Specification

`animation.json` describes how the project changes over time: frame durations, cels, frame tags and palettes. It is a required, UTF-8 encoded [JSON](https://www.rfc-editor.org/rfc/rfc8259) file in the root of the archive. It is also required for projects with a single frame.

## Concepts

- A **frame** is a point on the timeline. Frames are numbered from `0`.
- A **cel** is the content of one layer in one frame. A layer has at most one cel per frame. A frame without a cel is empty on that layer.
- **Cel data** holds the image, position, opacity and user data of a cel. Cels that refer to the same cel data are **linked**: a change to one of them applies to all of them.

## Example

Two frames of a walk cycle. The background is linked across both frames, while the character has a separate image in each.

```json
{
  "frames": [
    { "duration": 100 },
    { "duration": 150 }
  ],
  "layers": [
    { "id": "character",  "cels": [ { "frame": 0, "data": 1 }, { "frame": 1, "data": 2 } ] },
    { "id": "background", "cels": [ { "frame": 0, "data": 3 }, { "frame": 1, "data": 3 } ] }
  ],
  "celData": [
    { "id": 1, "src": "data/cel1.png", "x": 12, "y": 8 },
    { "id": 2, "src": "data/cel2.png", "x": 13, "y": 8, "opacity": 200 },
    { "id": 3, "src": "data/cel3.png", "userData": { "text": "static", "color": "#ff0000ff" } }
  ],
  "tags": [
    { "name": "walk", "from": 0, "to": 1, "direction": "ping-pong", "color": "#000000ff" }
  ],
  "palettes": [
    { "frame": 0, "colors": [ { "color": "#00000000" }, { "color": "#1a1c2cff", "name": "Ink" } ] }
  ]
}
```

Colors are written as `#rrggbbaa` strings. Readers must ignore unknown fields.

## `frames`

One entry per frame, in timeline order. The number of entries must equal `frameCount` in [`meta.json`](02_metadata.md).

| Field      | Type    | Required | Description |
| ---------- | ------- | -------- | ----------- |
| `duration` | integer | yes      | Frame duration in milliseconds, `1`–`65535`. |

## `layers`

Assigns cels to the layers defined in [`stack.xml`](01_layers-stack.md). Layers without cels may be left out.

| Field          | Type    | Required | Description |
| -------------- | ------- | -------- | ----------- |
| `id`           | string  | yes      | The `id` of a `layer` element in `stack.xml`. |
| `cels[].frame` | integer | yes      | Frame number. Must be unique within the layer. |
| `cels[].data`  | integer | yes      | The `id` of an entry in `celData`. |

## `celData`

| Field      | Type    | Required | Default | Description |
| ---------- | ------- | -------- | ------- | ----------- |
| `id`       | integer | yes      |         | Positive number, unique within the file. |
| `src`      | string  | yes      |         | Path to the image, relative to the archive root. Several entries may share one image. |
| `x`, `y`   | integer | no       | `0`     | Signed offset of the image on the canvas, in pixels. |
| `opacity`  | integer | no       | `255`   | Cel opacity, `0`–`255`. It is combined with the layer opacity. |
| `userData` | object  | no       | none    | `text` (string) and `color` (`#rrggbbaa`), both optional. |

Every entry must be used by at least one cel. Cels on different layers must not share cel data.

## Image data

Cel images are PNG files stored in `data/`. Their pixel format follows `colorMode` in `meta.json`:

| `colorMode` | PNG format |
| ----------- | ---------- |
| `rgb`       | 8 bits per channel RGBA |
| `grayscale` | 8 bits per channel gray with alpha |
| `indexed`   | 8-bit indexed color |

For indexed projects, the pixel values are the palette indices. Writers fill the PNG's `PLTE` and `tRNS` chunks from the palette of a frame that uses the image, so that other applications can display it. Besprited reads only the indices and takes the colors from `palettes`.

## `tags`

Optional list of named frame ranges.

| Field       | Type    | Required | Default     | Description |
| ----------- | ------- | -------- | ----------- | ----------- |
| `name`      | string  | yes      |             | Tag name. |
| `from`      | integer | yes      |             | First frame of the range. |
| `to`        | integer | yes      |             | Last frame of the range (inclusive). Must not be lower than `from`. |
| `direction` | string  | no       | `forward`   | `forward`, `reverse` or `ping-pong`. |
| `color`     | string  | no       | `#000000ff` | Color of the tag on the timeline. |

## `palettes`

At least one palette is required. Each palette applies from its `frame` until the frame of the next one. Entries are sorted by `frame`, and the first one must use frame `0`.

| Field            | Type    | Required | Description |
| ---------------- | ------- | -------- | ----------- |
| `frame`          | integer | yes      | First frame that uses the palette. |
| `colors[].color` | string  | yes      | Color with alpha. The position in the list is the palette index. |
| `colors[].name`  | string  | no       | Entry name, at most 255 bytes in UTF-8. |

A palette may have more than 256 colors (up to 65536), although indexed images can only refer to the first 256.

## Relation to `stack.xml`

`stack.xml` is a still preview of frame `0`, so that OpenRaster-based tools can show the layers:

- `src`, `x` and `y` of each `layer` element repeat the values of its cel in frame `0`.
- A layer without a cel in frame `0` refers to a fully transparent 1×1 PNG.
- `opacity` in `stack.xml` is the layer opacity only. The preview therefore ignores cel opacity, while `mergedimage.png` includes it.

When loading, `animation.json` takes precedence for everything related to cels.
