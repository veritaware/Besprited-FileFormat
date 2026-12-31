# Metadata Specification

`meta.json` holds the project properties that are set only once per file and that `stack.xml` can't express. It is a required, UTF-8 encoded [JSON](https://www.rfc-editor.org/rfc/rfc8259) file in the root of the archive.

## Example

```json
{
  "colorMode": "indexed",
  "transparentIndex": 0,
  "frameCount": 4
}
```

## Fields

| Field              | Type    | Required | Description |
| ------------------ | ------- | -------- | ----------- |
| `colorMode`        | string  | yes      | `rgb`, `grayscale` or `indexed`. Applies to the whole project. |
| `transparentIndex` | integer | no       | Palette index treated as transparent, `0`–`255`. The default is `0`. Only meaningful when `colorMode` is `indexed`. |
| `frameCount`       | integer | yes      | Number of frames, `1`–`65535`. |

Readers must ignore unknown fields.

## Properties stored elsewhere

| Property | Location |
| -------- | -------- |
| Canvas width and height | `w` and `h` of the [`image` element](01_layers-stack.md#image-element) |
| Format specification version | `version` of the [`image` element](01_layers-stack.md#image-element) |
| Layer properties | [`stack.xml`](01_layers-stack.md) |
| Frame durations, cels, frame tags and palettes | [`animation.json`](03_animation.md) |
