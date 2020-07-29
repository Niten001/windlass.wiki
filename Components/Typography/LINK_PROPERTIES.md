[Home](https:///github.com/Niten001/windlass/wiki/) / [Components](https:///github.com/Niten001/windlass/wiki/Components) / [Typography](https:///github.com/Niten001/windlass/wiki/Typography) / [LINK_PROPERTIES](https://github.com/Niten001/windlass/wiki/LINK_PROPERTIES)

## About

UID: [`[wl_Ok39p]`](https://github.com/Niten001/windlass/blob/master/components/typography/typography.js#L233) [<sup>\[?\]</sup>](https://github.com/Niten001/windlass/wiki#unique-identifier-uid)

[LINK_PROPERTIES](https://github.com/Niten001/windlass/wiki/LINK_PROPERTIES) provides an interface for the properties used on all link components. [LINK_PROPERTIES](https://github.com/Niten001/windlass/wiki/LINK_PROPERTIES) extends the [TYPOGRAPHY_PROPERTIES](https://github.com/Niten001/windlass/wiki/TYPOGRAPHY_PROPERTIES) type.

These properties can be accessed on the `this.props` variable for any structure/component whose properties are either of the type [LINK_PROPERTIES](https://github.com/Niten001/windlass/wiki/LINK_PROPERTIES) or an interface that extends the [LINK_PROPERTIES](https://github.com/Niten001/windlass/wiki/LINK_PROPERTIES) type.

#### Syntax

```javascript
class LINK_PROPERTIES extends TYPOGRAPHY_PROPERTIES = {
    String          download    (optional) (Default: "");
    String          link        (optional) (Default: "");
    LINK_VARIANTS   variant     (optional) (Default: "");
};
```

#### Members

`download`

Type: **String**

Sets the *download* attribute of the the link component. (optional) (Default: "")

`link`

Type: **String**

Sets the *href* attribute of the the link component. (optional) (Default: "")

`variant`

Type: [**LINK_VARIANTS**](https://github.com/Niten001/windlass/wiki/LINK_VARIANTS)

Sets the *rel* attribute of the highest order element within the link component. (optional) (Default: "")
