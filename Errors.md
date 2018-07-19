> This page is work in progress. It does not describe the actual state of the product as of now.

When Vaadin.Router is minified for production, it logs a bare minimum of error details should an error happen. This is done to keep the production bundle size small by not shipping all the error checking and diagnostic code to your end users. They probably do not need it anyway. A minified version of Vaadin.Router would only log an error code from the list below.

And during development (when Vaadin.Router is not minified) the full diagnostic info is logged straight to the browser console.


### VR101
#### Unsupported `bundle` type

The file set as a `bundle` for a route object has an unsupported extension. Currently Vaadin.Router supports loading `.js` and `.mjs` bundles. If you need to load a bundle of another type, check an example on the [Code Splitting](https://vaadin.github.io/vaadin-router/vaadin-router/demo/#vaadin-router-code-splitting-demos) demos page.


### VR102
#### Unexpected `routes` object format

The object passes in the `setRoutes()` method has an unexpected type of format. Or maybe it's `null` or `undefined`. Check the API docs for the [`setRoutes()`](https://vaadin.github.io/vaadin-router/vaadin-router/#/classes/Vaadin.Router#method-setRoutes) method for details.


### VR103
#### Unexpected `route` object format

One of the route objects passes into the `setRoutes()` method has an unexpected type of format. Or maybe it's `null` or `undefined`. Check the API docs for the [`setRoutes()`](https://vaadin.github.io/vaadin-router/vaadin-router/#/classes/Vaadin.Router#method-setRoutes) method for details.