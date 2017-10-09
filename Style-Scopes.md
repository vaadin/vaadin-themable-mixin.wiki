With the introduction of Shadow DOM, styles on a webpage can be divided into two groups: 
1. Styles affecting elements in the [global scope](https://github.com/vaadin/vaadin-themable-mixin/wiki/Style-Scopes#global-style-scope), i.e. traditional styles
2. Styles affecting elements inside a [local scope](https://github.com/vaadin/vaadin-themable-mixin/wiki/Style-Scopes#local-style-scope-shadow-dom), i.e. styles inside a shadow DOM

## Global Style Scope

On a regular website, all elements are inside the same global style scope, and can be styled with global stylesheets (either `<link rel="stylesheet">` or `<style>` elements), using regular CSS selectors.

### Example: Global stylesheet
![](https://www.dropbox.com/s/4nxndstebfjhu4z/vaadin-text-field-light-dom.png?raw=1)

The only thing we can style using global styles is the whole `<vaadin-text-field>` element, but nothing inside it, like the *label* or the *input field*.

For example, we could have the following styles in an imported stylesheet:

```css
vaadin-text-field {
  border: 1px solid gray;
}
```

And it would produce the following result:

![](https://www.dropbox.com/s/4lkvmuudludhey4/vaadin-text-field-border.png?raw=1)

## Local Style Scope (Shadow DOM)

Styling Web Components (or custom elements to be more precise), which use shadow DOM, is different from styling regular websites.

When a custom element has its own shadow DOM, the browser creates a new style scope for the elements that are placed inside the shadow DOM hierarchy, and CSS selectors in global stylesheets can’t affect those elements.

The only CSS selectors that can affect the elements inside a shadow DOM need to be in a `<style>` element which is somewhere inside the shadow DOM hierarchy. At the same time, the styles inside a shadow DOM can’t affect elements outside the shadow DOM. The styles are placed in the “local style scope” of the shadow DOM.

### Example: Local style

![](https://www.dropbox.com/s/dtl7ha54xnb7un1/vaadin-text-field-shadow-dom.png?raw=1)

Only the `<style>` element highlighted in the inspector can affect the elements inside the `<vaadin-text-field>` element’s shadow DOM.

For example, if we move the same styles from the previous example inside the `<style>` element inside the shadow DOM, the result is the same as without the style rules:

```html
#shadow-root (open)
  <style>
    vaadin-text-field {
      border: 1px solid gray;
    }
  </style>
```

![](https://www.dropbox.com/s/66af3mw26grxdc3/vaadin-text-field.png?raw=1)

That is because there are no `<vaadin-text-field>` elements inside the shadow DOM. If we want the same result as with the global stylesheet, we need to use the `:host` selector to match the element which is the “host” for this shadow DOM or style scope:

```html
#shadow-root (open)
  <style>
    :host {
      border: 1px solid gray;
    }
  </style>
```

Then we get the same result as with the global stylesheet:

![](https://www.dropbox.com/s/4lkvmuudludhey4/vaadin-text-field-border.png?raw=1)

If we wanted to move the border to the actual text input element, we would need to inspect the shadow DOM hierarchy and see which selector would match that particular element. For `<vaadin-text-field>`, the correct selector would be `[part="input-field"]`:

```html
#shadow-root (open)
  <style>
    [part="input-field"] {
      border: 1px solid gray;
    }
  </style>
```
![](https://www.dropbox.com/s/9zo4te8pz74oe9q/vaadin-text-field-input-border.png?raw=1)

## Read next:
- [Adding Styles to Local Scope](https://github.com/vaadin/vaadin-themable-mixin/wiki/Adding-Styles-to-Local-Scope): learn how to inject styles in an element’s local scope
- [Stylable Shadow Parts](https://github.com/vaadin/vaadin-themable-mixin/wiki/Stylable-Shadow-Parts): learn about the selectors you can safely use in the local style scope of themable elements