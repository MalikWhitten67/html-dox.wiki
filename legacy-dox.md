# This is wiki for previous versions of dox


## Custom Components in Dox

In Dox, custom components play a crucial role in separating HTML code and improving the efficiency and organization of large applications. Unlike some other frameworks, Dox does not impose strict naming conventions for components, allowing developers to name them as they prefer. However, it is advisable to follow a consistent naming convention to ensure clarity and avoid conflicts.

### Naming Conventions

When creating custom components in Dox, it's essential to choose meaningful and unique names for your elements. Think of these elements as identifiers (similar to IDs) that should not be used more than once within a render tag or when importing them as components.

For example, if you create a component called `<navbar>`, and then import it or use it within another component, make sure not to use the same `<navbar>` name for a different element. This can lead to confusion and make the HTML structure more cumbersome.

### Proper Usage Example

Let's take a look at an example of proper usage for a navbar component:

**navbar.html:**
```html
<navbar>
  <div class="navbar bg-base-100">
    <div class="flex-1">
      <a class="btn btn-ghost normal-case text-xl">Dox</a>
    </div>
    <div class="flex-none">
      <ul class="menu menu-horizontal px-1">
        <li><a>Wishlist</a></li>
        <li>
          <details>
            <summary>Cart</summary>
            <ul class="p-2 bg-base-100">
              <li><a>Todo</a></li>
              <li><a>Link 2</a></li>
            </ul>
          </details>
        </li>
      </ul>
    </div>
  </div>
</navbar>
<export>
  navbar
</export>
```

**main.html:**
```html
<import src="./components/navbar.html" exports="navbar">
<app>
  <navbar></navbar>
</app>
<export>
  app
</export>
```

In this example, we have a `navbar` component defined in the `navbar.html` file. It is imported into the `main.html` file using the `<import>` tag, and then used within the `<app>` component as `<navbar></navbar>`. By following this approach, we ensure that the `navbar` component is only set once within a file, unless there is a specific need to use it multiple times.

By organizing our code in this way, we maintain cleaner and more structured HTML, avoiding unnecessary duplication of elements and promoting reusability.

Remember, while components like buttons can be used multiple times, components like the navbar do not need to be repeated within a single file unless there is a specific requirement.

By adhering to these best practices, we can create more maintainable and efficient Dox applications.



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


## State Management
Dox provides built-in state management methods, such as `effect()` for getting updated values in JavaScript, `[state='val']` to set the state of an element and change its innerHTML, `setState()` for setting state, and `getState()` for retrieving state. Here's an example of how to use states in Dox:

```js
let counter = 0;
setState('counter', counter); // initial state

setInterval(() => {
  counter++;
  setState('counter', counter);
}, 1000);
```

```html
<div state="counter"></div>
```

You can also use the `effect()` method to listen to state changes and perform actions based on the updated state:

```js
effect('counter', (state) => {
  // Use the updated state
});
```

Additionally, you can retrieve the state using the `getState()` method:

```js
getState('counter');
```

It's important to note that  dox:state   is not limited to setting the innerHTML of an element. You can use setState with any element that returns a value on events, such as inputs, forms, textareas, contenteditable elements, and more. For example, you can use the `onchange` event of an input element to set the state to the `e.target.value`:

```html
<input type="text" onchange="setState('inputValue', e.target.value)">
```

This allows you to incorporate state management in various aspects of your application, providing dynamic updates and interaction.



## Data Manipulation

### Dynamic Variable Manipulation

In Dox, you have the ability to change variables dynamically, allowing for real-time data management and rendering. The `dox.setVar(variable, json)` method enables you to modify the data of a variable, similar to React state hooks. This approach ensures that your application remains dynamic and can adapt to changing data without any blocking time. The variable is rendered before the execution of the route, ensuring seamless updates.

Let's see an example:

```js
const app = new Router()
app.get('/', (req) => {
  console.log('home')

  dox.querySelector("[map]").html('<span class="loading loading-lg mx-auto flex justify-center h-screen "></span>')
  fetch('https://newsapi.org/v2/everything?domains=cnn.com&apiKey={no-u-cant-have-it :}')
    .then((response) => {
      return response.json();
    })
    .then((myJson) => {
      dox.setVar('js', myJson.articles); // 100 articles
    })
})

app.route()
```

In the above code, we have a route that fetches data from an API and updates the `js` variable using `dox.setVar()`. The fetched JSON data is assigned to the `js` variable, allowing it to be used in the HTML template.

> Note: If styling the layout order is:  `[map="varname"]` > `container-map="varname"` - generated by dox >  rendered  elements !

```html
<import src="./components/navbar.html" exports="navbar">

<var name="js"></var>

<app>
  <navbar></navbar>
  <span map="js"></span>
</app>

{{map(js).return(){
    <div class="card">
      <div class="card-body">
        <h1>{js.author}</h1>
        <h2>{js.title}</h2>
        <img src="{js.urlToImage}" alt="" class="w-32 h-32">
        <p>{js.description}</p>
        <a href="{js.url}">Read more</a>
      </div>
    </div>
  }}}


<export>
  app
</export>
```

In the HTML code, we use the `map` attribute to map the `js` variable to a `<span>` element. The `map()` method dynamically renders the mapped HTML based on the content of the `js` variable. Each item in the `js` array is rendered as a `<div>` element with the article details.

The output would be similar to the following:

<img alt="map output" src="https://user-images.githubusercontent.com/65188863/251594852-ff20d61e-f863-4189-9ec0-f98711a61f69.png" width="500">

By utilizing dynamic variable manipulation in Dox, you can seamlessly update your application's data and render it in real-time, providing an engaging user experience.



## Types

Dox provides type safety as an optional feature. Adding type checking to your Dox applications can enhance the development process, catch potential errors, and improve code quality. TypeScript enthusiasts may particularly appreciate this feature.

To use type safety in Dox, you can define types using the `typeof=":<Type>"` attribute in your application. The valid types include `<String>`, `<Array>`, `<Boolean>`, `<Number>`, and `<Json>`.

Here's an example:

```html
 <var name="color" typeof="{{:<String>}}">
</var>
<app prop=":color" typeof="{{:<Boolean>}}">
<h1> Hello world </h1>
</app>
```

In the example above, we define the type of the `color` variable as `String. Similarly, the type of the `color` prop is defined as `Boolean` with a default value of `true`.

When using these types, Dox will perform type checking and raise errors if the values assigned to variables or props don't match the specified types.

For example:

```html
<var name="color" typeof="{{:<String>}}">
  222
</var>
```

In the above code snippet, the value assigned to the `color` variable is a number, which doesn't match the expected `String` type. Dox will raise an error indicating the type mismatch.

Similarly, when using props:

```html
<render route="/" title="hello world"
<app color="true">
</app>
</render>
```

If the `color` prop is expected to be a `Boolean`, assigning a string value will result in a type mismatch error.

Enabling type safety in your Dox application can help catch potential issues during development and ensure the correctness of your code, especially in production environments.



## Variables

The `<var>` element in Dox allows you to define and use variables within your HTML code. It functions similarly to setting a variable in JavaScript, but with the added ability to perform template implosion. Here's a concise explanation of using `<var>` in Dox:

`<var name>`: Use this syntax to create a variable and set a specific window variable to the inner HTML value. The variable can be a string, number, JSON, or HTML.
Use variables when you need to reuse a value multiple times within a file or want to separate them from the rest of your component for easier access and value manipulation.
To create a variable named `url` with the value `https://google.com`:
  ```html
  <var name="url">
  https://google.com
  </var>
  ```
 You can access the created variable in the browser's developer tools by typing `window[url]`.
Variables can be used to set innerHTML text or element values, as well as to be used as attributes.
Example: Using a variable to manage colors in your application:

  ```html
  <var name="red">
  red
  </var>

  <app>
   <div style="color:{{red}}">
    this text will be red
   </div>
  </app>
  ```
  In this example, the variable `red` manages the color "red," and it is used to set the color of a `<div>`. The `{{red}}` template expression is replaced with the value of the `red` variable.

You can apply this variable concept to links, images, or any other element that utilizes attributes or innerHTML. By using variables, you can manage and reuse values more efficiently within your Dox components.



