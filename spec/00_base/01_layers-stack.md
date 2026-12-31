# Layers Stack Specification

This file defines basic project metadata and the layer stack.

It is based on the OpenRaster [Layers Stack Spec](https://openraster.org/baseline/layer-stack-spec.html) with additional support for the [Selection](https://openraster.org/extensions/layer-selection-status.html) and [Edit Locking](https://openraster.org/extensions/layer-edit-locking-status.html) status extensions. Refer to those documents for the syntax schema and detailed descriptions.

## Example

```
<?xml version='1.0' encoding='UTF-8'?>
<image version="1.0.0" w="320" h="200">
  <stack>
    <stack name="Drag to install">
        <layer id="layer5" name="Icons Bg" src="data/image5.png" x="32" y="78" selected="true" />
        <layer id="layer4" name="Arrow" src="data/image4.png" x="131" y="88" selected="true" />
        <layer id="layer3" name="Text" src="data/image3.png" x="113" y="158" />
    </stack>
    <layer id="layer2" name="Besprited Logo" src="data/image2.png" x="52" y="25" move-locked="true" user-text="Final version" user-color="#ff0000ff" />
    <layer id="layer1" name="Background" src="data/image1.png" edit-locked="true" />
  </stack>
</image>
```

## Elements and Attributes

### `image` element

This is the root element of the document. The logical size of the image is given by the mandatory `w` and `h` attributes, which are positive integers. The content of the `image` element may extend beyond these bounds or cover only part of them, so the image should be cropped to (0,0,w,h) when displaying, printing or otherwise exporting to a context that requires a rectangular image.

The `version` attribute specifies the version of the Besprited File Format specification to which the file as a whole conforms. Values are xsd:strings that conform to SemVer 2.0.0.

## Common attributes for `layer` and non-root `stack` elements

### `name` attribute

The name of the object represented by an element. A Unicode string, encoded in the XML document’s own encoding.

### `opacity` attribute

The object’s opacity, expressed as a floating-point number for compatibility with OpenRaster. It is later multiplied by 255 and clamped to an unsigned byte value. Values range from `0.0` (fully transparent) to `1.0` (fully opaque). The default value is `1.0`.

If the layer/stack has an alpha channel, the alpha channel is multiplied by this opacity before blending.

### `visibility` attribute

The visibility of the object.

Valid values:

- `visible` – the layer/stack is displayed
- `hidden` – the layer/stack is not displayed

Default value: `visible`.

### `blending` attribute

The blending mode: the operation used when rendering this stack or layer over its backdrop.
It replaces the OpenRaster's `composite-op` attribute and partially maps to it when opening/saving `*.ora` files.

| Besprited `blending` mode | OpenRaster counterpart |
| ------------------------- | ---------------------- |
| `normal`                  | `svg:src-over`         |
| `multiply`                | `svg:multiply`         |
| `screen`                  | `svg:screen`           |
| `overlay`                 | `svg:overlay`          |
| `darken`                  | `svg:darken`           |
| `lighten`                 | `svg:lighten`          |
| `color-dodge`             | `svg:color-dodge`      |
| `color-burn`              | `svg:color-burn`       |
| `hard-light`              | `svg:hard-light`       |
| `soft-light`              | `svg:soft-light`       |
| `difference`              | `svg:difference`       |
| `exclusion`               | *(not supported)* [^1] |
| `hsl-hue`                 | `svg:hue`              |
| `hsl-saturation`          | `svg:saturation`       |
| `hsl-color`               | `svg:color`            |
| `hsl-luminosity`          | `svg:luminosity`       |
| `add`                     | *(not supported)*      |
| `subtract`                | *(not supported)*      |
| *(not supported)*         | `svg:dst-in`           |
| *(not supported)*         | `svg:dst-out`          |
| *(not supported)*         | `svg:src-atop`         |
| *(not supported)*         | `svg:dst-atop`         |

[^1] :  `svg:exclusion `is one of the valid blend modes listed in the [W3C Candidate Recommendation Draft](https://www.w3.org/TR/compositing-1/#blendingexclusion) for compositing and blending in CSS and SVG, but it is not listed in the [OpenRaster Specification](https://openraster.org/baseline/layer-stack-spec.html#composite-op-attribute) and hence not supported by it.

### `selected` attribute

The layer selection status, expressed as an [xsd:boolean](http://www.w3.org/TR/xmlschema-2/#boolean). True values (canonically `"true"`) mean that the layer is selected by the user and may be made active for editing after loading. False values (canonically `"false"`) indicate that the layer is not selected. The default is `false`.

### `edit-locked` attribute

The layer edit locking status, expressed as an [xsd:boolean](http://www.w3.org/TR/xmlschema-2/#boolean). True values (canonically `"true"`) mean that the layer was locked to prevent accidental edits and should be treated as non-editable after loading, if the editor supports such layers. False values (canonically `"false"`) indicate that the layer is not edit-locked and should be treated as editable immediately after loading. The default is `false`.

### `move-locked` attribute

The layer movement lock status, expressed as an [xsd:boolean](http://www.w3.org/TR/xmlschema-2/#boolean). True values mean that the layer's content can't be moved on the canvas. The default is `false`. Background layers can never be moved, regardless of this attribute.

### `user-text` and `user-color` attributes

User data that the user can attach to a layer. It has no effect on rendering.

- `user-text` – a free-form Unicode string. Line breaks must be written as `&#10;`, because XML parsers turn literal line breaks in attribute values into spaces. The default is an empty string.
- `user-color` – a color written as `#rrggbbaa`. The default is no color, which is equivalent to an alpha of `00`.

User data of cels is stored in [`animation.json`](03_animation.md#celdata).

### `stack` element

The `stack` element describes a group of layers. It may contain sub-stacks, layers or text elements. The first element in a stack is the uppermost.

The following attributes are optional on non-root stacks, but must be omitted on the root stack.

- `name`
- ~~`opacity`~~ *(not implemented yet)*
- `visibility`
- ~~`blending`~~ *(not implemented yet; only relevant when the stack is rendered as `isolate`, see the [`isolation` attribute](#isolation-attribute-not-implemented-yet))*
- ~~`isolation`~~ *(not implemented yet)*
- `selected`
- `edit-locked`
- `move-locked`
- `user-text`
- `user-color`

### ~~`isolation` attribute~~ *(not implemented yet)*

An isolated stack is rendered into a separate image, starting with a fully transparent backdrop.

Valid values:
- `isolate` – the stack is always rendered as isolated
- `auto` – the layers of the stack are rendered directly on the underlying backdrop, unless specified otherwise.

Default value: `isolate`.

### `layer` element

The `layer` element defines a graphical layer within a layer stack. Its image data is stored in a separate file within the Besprited file. The following attributes are required:

- `id` – a string that identifies the layer and is unique within the file. [`animation.json`](03_animation.md#layers) uses it to assign cels to the layer.
- `src` – the path to the data file for this layer. See the [File Layout Specification](00_file-layout.md#data) for the values allowed here.

The following attributes are optional on `layer` elements:

- `name`
- `x` and `y`
- `opacity`
- `visibility`
- `blending` (not relevant if the layer is at the bottom of an isolate stack)
- `selected`
- `edit-locked`
- `move-locked`
- `user-text`
- `user-color`
- `continuous` – [xsd:boolean](http://www.w3.org/TR/xmlschema-2/#boolean) value indicating whether the layer prefers linked cels, i.e. new frames link to the existing cel instead of copying it. The default is `false`.
- `background` – [xsd:boolean](http://www.w3.org/TR/xmlschema-2/#boolean) value indicating whether the layer is treated as the background layer. The default is `false`. **Note:** the file can contain ***only one*** background layer, and it can only be placed ***at the very bottom*** of the root stack. Background layers don't support an alpha channel: when a regular layer is converted into a background layer, Besprited blends it on top of the currently selected background (secondary) color.

### `x` and `y` attributes

These attributes are used on `layer` elements only. They give the horizontal and vertical offset in pixels. Both are signed integers with a default value of `0`. When both are zero, the layer source is drawn at the top-left corner.
