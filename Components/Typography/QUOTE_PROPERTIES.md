[Home](https:///github.com/Niten001/windlass/wiki/) / [Components](https:///github.com/Niten001/windlass/wiki/Components) / [Typography](https:///github.com/Niten001/windlass/wiki/Typography) / [QUOTE_PROPERTIES](https://github.com/Niten001/windlass/wiki/QUOTE_PROPERTIES)

## About

UID: [`[wl_etNkx]`](https://github.com/Niten001/windlass/blob/master/src/components/typography/typography.js#L289) [<sup>\[?\]</sup>](https://github.com/Niten001/windlass/wiki#unique-identifier-uid)

[QUOTE_PROPERTIES](https://github.com/Niten001/windlass/wiki/QUOTE_PROPERTIES) provides an interface for the properties used on all Quote components. [QUOTE_PROPERTIES](https://github.com/Niten001/windlass/wiki/QUOTE_PROPERTIES) extends the [TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) type.

These properties can be accessed on the `this.props` variable for any structure/component whose properties are either of the type [QUOTE_PROPERTIES](https://github.com/Niten001/windlass/wiki/QUOTE_PROPERTIES) or an interface that extends the [QUOTE_PROPERTIES](https://github.com/Niten001/windlass/wiki/QUOTE_PROPERTIES) type.

#### Syntax

```javascript
class QUOTE_PROPERTIES extends TYPOGRAPHY_PROPERTIES = {
    String  source  (optional) (Default: "");
};
```

#### Members

`source`

Type: **String**

Sets the *cite* attribute of the highest order element within the Quote component. (optional) (Default: "")
