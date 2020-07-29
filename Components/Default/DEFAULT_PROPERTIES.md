[Home](https:///github.com/Niten001/windlass/wiki/) / [Components](https:///github.com/Niten001/windlass/wiki/Components) / [Typography](https:///github.com/Niten001/windlass/wiki/Typography) / [DEFAULT_PROPERTIES](https://github.com/Niten001/windlass/wiki/DEFAULT_PROPERTIES)

## About

`[wl_EfQ6W]`

[DEFAULT_PROPERTIES](https://github.com/Niten001/windlass/wiki/DEFAULT_PROPERTIES) 

#### Syntax

```javascript
class DEFAULT_PROPERTIES = {
    String              class       (optional) (Default: "");
    String              content     (optional) (Default: "");
    DIRECTION_VALUES    direction   (optional) (Default: "");
    String              id          (optional) (Default: "");
    String              language    (optional) (Default: "");
    String              style       (optional) (Default: undefined);
    String              title       (optional) (Default: "");
    String[]            styleList   (optional) (Default: []);
};
```

#### Members

`class`

Type: **String**

Sets the *class* of the highest order element within the structure/component. (optional) (Default: `""`)

`content`

Type: **String**

Sets the *content* of the structure/component. (optional) (Default: `""`)

**[! Warning]**: *The value of `content` is not sanitised by default, be careful what you allow to write to this property. You can sanitise the value of `content` by calling the [sanitise()](https://github.com/Niten001/windlass/wiki/sanitise()) function around any values you write to this property.*

`direction`

Type: [**DIRECTION_VALUES**](https://github.com/Niten001/windlass/wiki/DIRECTION_VALUES)

Sets the *dir* of the highest order element within the structure/component. (optional) (Default: `""`)

`id`

Type: **String**

Sets the *id* of the highest order element within the structure/component. (optional) (Default: `""`)

`language`

Type: **String**

Sets the *lang* of the highest order element within the structure/component. (optional) (Default: `""`)

`style`

Type: **String**

Sets the *style* of the structure/component. (optional) (Default: `undefined`)

`title`

Type: **String**

Sets the *title* of the highest order element within the structure/component. (optional) (Default: `""`)

`styleList`

Type: **String**

Sets the list of styles applied to the structure/component by the [combineStyles()](https://github.com/Niten001/windlass/wiki/combineStyles()) function, before being overridden by the [style](https://github.com/Niten001/windlass/wiki/DEFAULT_PROPERTIES#style) property. (optional) (Default: `""`)
