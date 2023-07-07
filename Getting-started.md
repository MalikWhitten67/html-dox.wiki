# Installation

1. Using npm:
   ```shell
   npm install html-dox
   ```
   ```html
   <script src="node_modules/html-dox/html-dox-min.js"></script>
   ```

2. Downloading from GitHub:
   ```bash
   https://github.com/MalikWhitten67/html-dox/releases/latest
   ```
   ```html
    <script src="./path/to/html-dox.js"></script> 
   ```
3. Cdn **Not Recommended**
   ```html
   <script src="https://unpkg.com/html-dox@1.1.9-git-lts/html-dox-min.js"></script>
   ```

# Creating a component

```html
<!-- ./pages/SomeComponent.html -->
<SomeComponent props="text:color">
  <h1 style="color:{{color}}">{{text}}</h1>
</SomeComponent>
<export>
SomeComponent
</export>
```
# Importing pages

To import your base project files, you need to use the `<meta imports>` tag. This tag should be added to your HTML file and specify the files you want to import. For example:

```html
<meta imports="./path/to/file">
```

Note that the base JavaScript file for manipulating `dox` should be imported through the `<meta imports>` tag and not a regular `<script>` tag. This ensures that it is executed once `dox` has finished processing and can find `dox` component elements.

# Rendering 

To render your component with props, you can use the `<render>` tag. Specify the `route`, `title`, and `position` attributes to indicate where and how the component should be rendered. For example:

```html
<render route="/" title="home" position="first">
  <SomeComponent text="hello world" color="blue"></SomeComponent>
</render>
```

In JavaScript, you can define the routes and initialize the router to update the DOM with the changes. Here's an example:

```js
const app = new Router();
app.get('/', (req) => {
 code in here when user visits route will be executed
});
app.route() // initialize the router
```
