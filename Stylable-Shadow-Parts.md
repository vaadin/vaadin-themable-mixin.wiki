*Read the documentation about [Styles Scopes](https://github.com/vaadin/vaadin-themable-mixin/wiki/Style-Scopes) and [Adding Styles to Local Scope](https://github.com/vaadin/vaadin-themable-mixin/wiki/Adding-Styles-to-Local-Scope) before continuing.*

## Stylable parts

Only certain elements inside a themable element (i.e. a Polymer element extending [`ThemableMixin`](https://github.com/vaadin/vaadin-themable-mixin)) should be styled. Other elements should be considered as an internal implementation detail, and you should not expect these elements to remain constant or be available.

The stylable elements have the `part` attribute, which gives the elements a descriptive name.

#### Example: stylable parts of vaadin-text-field
![](https://www.dropbox.com/s/g6l4xzujk8k7wda/vaadin-text-field-parts.png?raw=1)

## Supported selectors

The stylable elements (marked with a `part` attribute) should only be targeted using the `[part="..."]` attribute selector.

```css
[part="input-field"] {
  ...
}
```

Use `part~="..."` to match a part which might have multiple names, for example the cells inside a `<vaadin-grid>` which can have multiple names like `part="cell body-cell"`. You can use this type of attribute selector in all cases, it’ll work for parts with only one name as well.

```css
[part~="cell"] {
  /* Styles that affect all grid cells, including header, body and footer cells */
}

[part~="body-cell"] {
  /* Styles that only affect all body cells */
}
```