When a themable element (i.e. element extending `ThemableMixin`) has one or more custom theme modules defined for it, the default theme is not applied.

If you want to make small adjustments or additions to the default theme module (usually named `element-name-default-theme`) you can include it in your custom theme module explicitly using `<style include="...">`:

#### Example: extending the default theme of vaadin-text-field
```html
<!-- Define the theme module (in index.html or in a separate HTML import) -->
<dom-module id="my-text-field-theme" theme-for="vaadin-text-field">
  <template>
    <style include="vaadin-text-field-default-theme">
      ...
    </style>
  </template>
</dom-module>
```

You can use `<style include="...">` to include any other style modules in your theme module as well, if you have some other shared styles you want to include for an element.