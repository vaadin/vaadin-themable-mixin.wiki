*Read the documentation about [Styles Scopes](https://github.com/vaadin/vaadin-themable-mixin/wiki/Style-Scopes) before continuing.*


## Property inheritance

Currently, the only global CSS that can affect styles inside a shadow DOM’s local scope are properties that are inherited. Properties can be inherited by default, like `font-family` or all [CSS Custom Properties](https://www.w3.org/TR/css-variables/), or explicitly by the custom element, using the `inherit` property value.


#### Example: using a custom property to affect the styles in a local scope
```html
<custom-style>
  <style>
    vaadin-combo-box {
      --vaadin-combo-box-overlay-max-height: 50vh;
    }
  </style>
</custom-style>
```

*Note: for cross-browser compatibility, [use the `<custom-style>` element](https://www.polymer-project.org/2.0/docs/devguide/style-shadow-dom#custom-style).

*Note: check the API documentation of each element for the custom properties they expose. See the [API documentation for vaadin-combo-box](https://vaadin.com/elements/vaadin-combo-box/html-api/elements/Vaadin.ComboBoxElement#styling) for example.*


#### Example: explicitly inheriting a property value from the global scope into local scope
```html
#shadow-root
  <style>
    :host {
      background-color: inherit;
    }
  </style
```


## Selector matching

The web platform doesn’t currently provide a way to write selectors in the global scope that would match elements in a local scope (Oct 2017). There’s a [CSS spec proposal](http://tabatkins.github.io/specs/css-shadow-parts/) that will add that, but for now, we need to work around this limitation using proprietary solutions, like Vaadin’s [`ThemableMixin`](https://github.com/vaadin/vaadin-themable-mixin).


## Theme modules

Polymer elements extending [`ThemableMixin`](https://github.com/vaadin/vaadin-themable-mixin) allow you to inject styles into their local scope by defining new [Polymer style modules](https://www.polymer-project.org/2.0/docs/devguide/style-shadow-dom#style-modules) in the global scope. You specify the targeted element using the `theme-for` attribute.

```html
<dom-module id="my-theme-module" theme-for="my-element">
  <template>
    <style>
      /* Styles which will be included in my-element local scope */
    </style>
  </template>
</dom-module>
```

You can place these “theme module” definitions directly in your `index.html` or in a separate HTML import.

The `id` attribute of the theme module should be unique. You can also re-use an existing id if you want to override a previously defined/imported module.

The value of the `theme-for` attribute can be a space-separated list of element names, and can contain wildcard element names as well.</p>

#### Examples of valid `theme-for` attribute values:
 - `"vaadin-button"`
 - `"vaadin-overlay vaadin-date-picker-overlay"`
 - `"vaadin-*"`


### Theme modules are global

When creating a theme module for an element, the styles in that theme module will apply to all instances of that element. The styles are always “global” in that sense and can’t be scoped by default with anything.


## Scoping styles in a theme module

There are two ways to scope the styles that you write in a theme module.

 1. **Expose new custom properties**  
This is the recommended first option for simple situations. If you end up exposing more than a handful of properties, you should consider the second option.
 2. **Use scoping selectors**  
This approach is used by the built-in variations in Vaadin themes (Valo and Material), i.e. `theme` attribute. The downside of this approach is that you end up adding the styles to all instances, even though only some instances will need those styles.

#### Example: expose new custom properties
```html
<!-- Define the theme module (in index.html or in a separate HTML import)-->
<dom-module id="my-text-field-theme" theme-for="vaadin-text-field">
  <template>
    <style>
      [part="input-field"] {
        background-color: var(--input-field-background-color, #fff);
      }
    </style>
  </template>
</dom-module>

<!-- Use the new custom property -->
<custom-style>
  <style>
    .some-part-of-my-app vaadin-text-field {
     --input-field-background-color: #eee;
    }
  </style>
</custom-style>

<div class="some-part-of-my-app">
  <vaadin-text-field></vaadin-text-field>
</div>
```

#### Example: use scoping selectors

```html
<!-- Define the theme module (in index.html or in a separate HTML import)-->
<dom-module id="my-text-field-theme" theme-for="vaadin-text-field">
  <template>
    <style>
      :host(.special-field) [part="input-field"] {
        background-color: #000;
        color: #fff;
        border: 2px solid #fff;
        border-radius: 9px;
        ...
      }
    </style>
  </template>
</dom-module>

<!-- Use the new scoping selector anywhere in your app -->
<div>
  <vaadin-text-field class="special-field"></vaadin-text-field>
</div>
```

## Read next
- [Stylable Shadow Parts](https://github.com/vaadin/vaadin-themable-mixin/wiki/Stylable-Shadow-Parts): learn about the selectors you can safely use in the local style scope of themable elements

You might also want to check [Polymer’s styling documentation](https://www.polymer-project.org/2.0/docs/devguide/style-shadow-dom)