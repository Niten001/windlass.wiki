[Home](https:///github.com/Niten001/windlass/wiki/) / [Components](https:///github.com/Niten001/windlass/wiki/Components) / [Typography](https:///github.com/Niten001/windlass/wiki/Typography) / [TEXT_PROPERTIES](https://github.com/Niten001/windlass/wiki/TEXT_PROPERTIES)

## About

UID: [`[wl_l42Im]`](https://github.com/Niten001/windlass/blob/master/components/typography/typography.js#L133) [<sup>\[?\]</sup>](https://github.com/Niten001/windlass/wiki#unique-identifier-uid)

[TEXT_PROPERTIES](https://github.com/Niten001/windlass/wiki/TEXT_PROPERTIES) provides an interface for the properties used on all text components. [TEXT_PROPERTIES](https://github.com/Niten001/windlass/wiki/TEXT_PROPERTIES) extends the [TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) type.

These properties can be accessed on the `this.props` variable for any structure/component whose properties are either of the type [TEXT_PROPERTIES](https://github.com/Niten001/windlass/wiki/TEXT_PROPERTIES) or an interface that extends the [TEXT_PROPERTIES](https://github.com/Niten001/windlass/wiki/TEXT_PROPERTIES) type.

#### Syntax

```javascript
class TEXT_PROPERTIES extends TYPOGRAPHY_PROPERTIES = {
    TEXT_VARIANTS   variant     (optional) (Default: TEXT_VARIANTS.DEFAULT);
};
```

#### Members

`variant`

Type: [**TEXT_VARIANTS**](https://github.com/Niten001/windlass/wiki/TEXT_VARIANTS)

Sets the *element tag* of the highest order element within the typography structure/component. (optional) (Default: TEXT_VARIANTS.DEFAULT)
