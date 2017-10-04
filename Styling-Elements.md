# About Web Components, Shadow DOM and Style Scopes

## Global Style Scope

On a regular website, all elements are inside the same global “style scope”, and can be styled with global stylesheets (either `<link rel="stylesheet"> or `<style>` elements), using regular CSS selectors.

#### Global styles

![](https://www.dropbox.com/s/4nxndstebfjhu4z/vaadin-text-field-light-dom.png?raw=1)

The only thing we can style using global styles is the whole `<vaadin-text-field>` element, but nothing inside it, like the *label* or the *input field*.

## Shadow DOM

Styling Web Components (or custom elements to be more precise), which use shadow DOM, is different from styling regular websites.

When a custom element has its own shadow DOM, the browser creates a new “style scope” for the elements that are placed inside the shadow DOM hierarchy, and CSS selectors in global stylesheets can’t affect those elements.

The only CSS selectors that can affect the elements inside a shadow DOM need to be in a `<style>` element which is somewhere inside the shadow DOM hierarchy. At the same time, the styles inside a shadow DOM can’t affect the elements outside the shadow DOM.

#### Scoped styles

![](https://www.dropbox.com/s/dtl7ha54xnb7un1/vaadin-text-field-shadow-dom.png?raw=1)

Only the `<style>` element highlighted in the inspector can affect the elements inside the `<vaadin-text-field>` element’s shadow DOM.

## Crossing the Shadow DOM boundary

Currently, the only things that can affect styles inside a shadow DOM are properties that are inherited, either by default (like `font-family`) or explicitly by the custom element by using the `inherit` property value.