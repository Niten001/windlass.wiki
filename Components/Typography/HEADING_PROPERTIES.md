[Home](https:///github.com/Niten001/windlass/wiki/) / [Components](https:///github.com/Niten001/windlass/wiki/Components) / [Typography](https:///github.com/Niten001/windlass/wiki/Typography) / [HEADING_PROPERTIES](https://github.com/Niten001/windlass/wiki/HEADING_PROPERTIES)

## About

UID: [`[wl_Qtw13]`](https://github.com/Niten001/windlass/blob/master/src/components/typography/typography.js#L164) [<sup>\[?\]</sup>](https://github.com/Niten001/windlass/wiki#unique-identifier-uid)

[HEADING_PROPERTIES](https://github.com/Niten001/windlass/wiki/HEADING_PROPERTIES) provides an interface for the properties used on all Heading components. [HEADING_PROPERTIES](https://github.com/Niten001/windlass/wiki/HEADING_PROPERTIES) extends the [TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) type.

These properties can be accessed on the `this.props` variable for any structure/component whose properties are either of the type [HEADING_PROPERTIES](https://github.com/Niten001/windlass/wiki/HEADING_PROPERTIES) or an interface that extends the [HEADING_PROPERTIES](https://github.com/Niten001/windlass/wiki/HEADING_PROPERTIES) type.

#### Syntax

```javascript
class HEADING_PROPERTIES extends TYPOGRAPHY_PROPERTIES = {
    HEADING_VALUES  value   (optional) (Default: HEADING_VALUES.DEFAULT);
};
```

#### Members

`value`

Type: [**HEADING_VALUES**](https://github.com/Niten001/windlass/wiki/HEADING_VALUES)

Sets the *element tag* of the highest order element within the Heading component. (optional) (Default: HEADING_VALUES.DEFAULT)
