[Home](https:///github.com/Niten001/windlass/wiki/) / [Components](https:///github.com/Niten001/windlass/wiki/Components) / [Typography](https:///github.com/Niten001/windlass/wiki/Typography) / [TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES)

## About

UID: [`[wl_aWVfK]`](https://github.com/Niten001/windlass/blob/master/components/typography/typography.js#L22) [<sup>\[?\]</sup>](https://github.com/Niten001/windlass/wiki#unique-identifier-uid)

[TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) provides an interface for the properties used on all typography structures/components. [TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) extends the  [DEFAULT_PROPERTIES](https://github.com/Niten001/windlass/wiki/DEFAULT_PROPERTIES) type.

These properties can be accessed on the `this.props` variable for any structure/component whose properties are either of the type [TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) or an interface that extends the [TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) type.

#### Syntax

```javascript
class TYPOGRAPHY_PROPERTIES extends DEFAULT_PROPERTIES = {
    ALIGN_VALUES        align       (optional) (Default: undefined);
    COLOR || String     color       (optional) (Default: undefined);
    DISPLAY_VALUES      display     (optional) (Default: undefined);
    Boolean             noWrap      (optional) (Default: false);
    Boolean             paragraph   (optional) (Default: false);
    TRANSFORM_VALUES    transform   (optional) (Default: undefined);
};
```

#### Members

`algin`

Type: [**ALIGN_VALUES**](https://github.com/Niten001/windlass/wiki/ALIGN_VALUES)

Sets the *text-algin* style of the highest order element within the typography structure/component. (optional) (Default: undefined)

`color`

Type: [**COLOR**](https://github.com/Niten001/windlass/wiki/COLOR) **|| String**

Sets the *color* style of the highest order element within the typography structure/component. (optional) (Default: undefined)

`display`

Type: [**DISPLAY_VALUES**](https://github.com/Niten001/windlass/wiki/DISPLAY_VALUES)

Sets the *display* style of the highest order element within the typography structure/component. (optional) (Default: undefined)

`noWrap`

Type: **Boolean**

Sets the wrapping behaviour of the highest order element within the typography structure/component. If `true`, the content of this element will not wrap, but will instead truncate with a *text-overflow* ellipsis at the end of the line or typography structure/component. (optional) (Default: false)

`paragraph`

Type: **Boolean**

Sets the paragraph behaviour of the highest order element within the typography structure/component. If `true`, the typography structure/component will be wrapped in a set of `<p></p>` tags. (optional) (Default: false)

`transform`

Type: [**TRANSFORM_VALUES**](https://github.com/Niten001/windlass/wiki/TRANSFORM_VALUES)

Sets the *text-transform* style of the highest order element within the typography structure/component. (optional) (Default: undefined)

---

[TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) also adds the `algin`, `color`, `display`, `noWrap` and `transform` properties to the `styleList` property extended from [DEFAULT_PROPERTIES](https://github.com/Niten001/windlass/wiki/DEFAULT_PROPERTIES), so that they are included in the [combineStyles()](https://github.com/Niten001/windlass/wiki/combineStyles()) function.