[Home](https:///github.com/Niten001/windlass/wiki/) / [Components](https:///github.com/Niten001/windlass/wiki/Components) / [Typography](https:///github.com/Niten001/windlass/wiki/Typography) / [LIST_PROPERTIES](https://github.com/Niten001/windlass/wiki/LIST_PROPERTIES)

## About

UID: [`[wl_k6p3w]`](https://github.com/Niten001/windlass/blob/master/src/components/typography/typography.js#L528) [<sup>\[?\]</sup>](https://github.com/Niten001/windlass/wiki#unique-identifier-uid)

[LIST_PROPERTIES](https://github.com/Niten001/windlass/wiki/LIST_PROPERTIES) provides an interface for the properties used on all list components. [LIST_PROPERTIES](https://github.com/Niten001/windlass/wiki/LIST_PROPERTIES) extends the [TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) type.

These properties can be accessed on the `this.props` variable for any structure/component whose properties are either of the type [LIST_PROPERTIES](https://github.com/Niten001/windlass/wiki/LIST_PROPERTIES) or an interface that extends the [LIST_PROPERTIES](https://github.com/Niten001/windlass/wiki/LIST_PROPERTIES) type.

#### Syntax

```javascript
class LIST_PROPERTIES extends TYPOGRAPHY_PROPERTIES = {
    LIST_VALUES     value   (otional) (Default: "")
};
```

#### Members

`value`

Type: [**LIST_VALUES**](https://github.com/Niten001/windlass/wiki/LIST_VALUES)

Sets the *list-style-type* style of the highest order element within the link component. (optional) (Default: "")
