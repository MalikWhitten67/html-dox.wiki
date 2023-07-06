Dox provides type safety as an optional feature. Adding type checking to your Dox applications can enhance the development process, catch potential errors, and improve code quality. TypeScript enthusiasts may particularly appreciate this feature.

To use type safety in Dox, you can define types in the `<types>` section of your application. The valid types include String, Array, Boolean, Number, and Json. You can set default values for each type, ensuring proper handling and validation.

Here's an example:

```html
<!-- ./types/types.html -->
<types>
  <type var="color" type="String" default="green"></type>
  <type prop="color" type="Boolean" default="green"></type>
</types>
```

In the example above, we define the type of the `color` variable as `String` and provide a default value of "green". Similarly, the type of the `color` prop is defined as `Boolean` with a default value of `true`.

When using these types, Dox will perform type checking and raise errors if the values assigned to variables or props don't match the specified types.

For example:

```html
<var name="color">
  222
</var>
```

In the above code snippet, the value assigned to the `color` variable is a number, which doesn't match the expected `String` type. Dox will raise an error indicating the type mismatch.

Similarly, when using props:

```html
<app color="true">
</app>
```

If the `color` prop is expected to be a `Boolean`, assigning a string value will result in a type mismatch error.

Enabling type safety in your Dox application can help catch potential issues during development and ensure the correctness of your code, especially in production environments.