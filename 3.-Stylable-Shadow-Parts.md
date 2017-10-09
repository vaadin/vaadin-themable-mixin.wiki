*Read the documentation about [Styles Scopes](https://github.com/vaadin/vaadin-themable-mixin/wiki/Style-Scopes) and [Adding Styles to Local Scope](https://github.com/vaadin/vaadin-themable-mixin/wiki/Adding-Styles-to-Local-Scope) before continuing.*

## Stylable parts

In addition to the host element (i.e. the actual `<vaadin-text-field>` element), only certain elements inside a themable element (i.e. a Polymer element extending [`ThemableMixin`](https://github.com/vaadin/vaadin-themable-mixin)) should be styled. Other elements should be considered as an internal implementation detail, and you should not expect these elements to remain constant or be available.

The stylable elements have the `part` attribute, which gives the elements a descriptive name.

#### Example: stylable parts of vaadin-text-field
![](https://www.dropbox.com/s/g6l4xzujk8k7wda/vaadin-text-field-parts.png?raw=1)

## How do I know what parts are available?

The stylable parts of each Vaadin element are listed in their API documentation. See the [API documentation for vaadin-text-field](https://vaadin.com/elements/vaadin-text-field/html-api/elements/Vaadin.TextFieldElement#styling) for example.

## Supported selectors

### :host

The host element can be targeted using the `:host` selector.



### [part="..."] and [part~="..."]

The stylable elements (marked with a `part` attribute) should only be targeted using the `[part="..."]` attribute selector.

```css
[part="input-field"] {
  ...
}
```

Use `part~="..."` to match a part which might have multiple names, for example the cells inside a `<vaadin-grid>` which can have multiple names like `"cell"` and `"body-cell"`.

You can use this kind of attribute selector in all cases, if you want to be safe. It will work for parts with only one name as well.

```css
[part~="cell"] {
  /* Styles that affect all grid cells, including header, body and footer cells */
}

[part~="body-cell"] {
  /* Styles that only affect all body cells */
}
```

**Do not rely on the element type** which a part applies to. For example, given `<input type="text" part="value">`, you should not rely on the information that the element is actually a native `<input>` element. This is considered as an internal implementation detail, and the element type could change in the future (while the part name stays the same), for example to `<div contenteditable="true" part="value">`.