# This is wiki for previous versions of dox

## Router

HTML Dox includes a built-in router that enables you to define routes and specify what content should be rendered on each route. The router also allows you to access query parameters, route parameters, and wildcard routes.

To set up the router, you need to define the render route in your main HTML file:

```html
<render route="/" title="home">
  <app></app>
</render>
```
You can also create  `404` Routes - dox automatically notices it and when the current route is a mismatch it will be rendered.
```html
<render route="404" title="woops something went wrong">
<error></error>
</render>
```

In your `router.js` file, you can define the desired behavior for that route:

```js
const app = new Router(); // The router instance is bound to the window object

app.get('/:someroute/or/*', (req) => {
  // The 'req' object contains information about the route, params, query, and asterisk routes
});
```

In the example above, we define a route using `app.get()`. The route pattern `/someroute/or/*` matches routes that have a segment before "or" and any number of segments after it. For example, `/example/or/segment1/segment2` would match this route pattern.

The `req` object passed to the route handler contains information about the route, including the `params`, `query`, and `asterisk` values.

By accessing `req.params`, you can retrieve route parameters. For example, if the route is `/example/or/somevalue`, `req.params.someroute` would contain the value "example" and `req.params[0]` would contain "somevalue".

Query parameters can be accessed through `req.query`. For example, if the route is `/example/or/somevalue?param1=value1&param2=value2`, `req.query.param1` would contain "value1" and `req.query.param2` would contain "value2".

Wildcard routes are denoted by an asterisk (*) in the route pattern. The corresponding segment in the route will be available in `req.asterisk`. For example, if the route is `/example/or/somevalue/segment1/segment2`, `req.asterisk` would contain "somevalue/segment1/segment2".

By utilizing the HTML Dox router, you can define routes, access route parameters and query parameters, and handle wildcard routes, enabling you to create dynamic and responsive web applications.

