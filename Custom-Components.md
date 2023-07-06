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