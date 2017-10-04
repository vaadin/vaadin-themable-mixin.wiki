# About Web Components, Shadow DOM and Style Scopes

Styling Web Components, which use shadow DOM, is different from styling regular websites. On a regular website, all elements are inside the same global “style scope”, and can be styled with global stylesheets (either `<link rel="stylesheet"> or `<style>` elements), using regular CSS selectors.

When a Web Component has its own shadow DOM, the browser creates a new “style scope” for the elements that are placed inside the shadow DOM hierarchy.

