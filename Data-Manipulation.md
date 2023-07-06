**Props** allow you to set and modify values within the document. They are defined in component files and can be easily accessed and manipulated. For example:

```html
<myComponent text="hello world" textColor="green">
</myComponent>
```

With Dox, you can dynamically replace values using the `{{text}}` syntax. This pattern matches and replaces specific values in the innerHTML, resulting in faster rendering compared to traditional attribute-based searching.

**Variables** provide a direct and efficient way to manipulate data. They are scanned at the top of the chain, eliminating the need for extensive DOM traversal. You can use variables similarly to props, but they offer the added advantage of supporting array manipulation.

Dox's variable array mapping feature further enhances data manipulation and HTML rendering capabilities. It enables you to work with arrays and seamlessly generate corresponding HTML content.

By leveraging props and variables, Dox empowers developers to build web applications with minimal waiting time during rendering and increased control over data manipulation.