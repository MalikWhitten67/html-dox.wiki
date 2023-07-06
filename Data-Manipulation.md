# Dynamic Variable Manipulation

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

```html
<import src="./components/navbar.html" exports="navbar">

<var name="js"></var>

<app>
  <navbar></navbar>
  <span map="js"></span>
</app>

{{
  map(js).return() {
    <div class="card">
      <div class="card-body">
        <h1>{js.author}</h1>
        <h2>{js.title}</h2>
        <img src="{js.urlToImage}" alt="" class="w-32 h-32">
        <p>{js.description}</p>
        <a href="{js.url}">Read more</a>
      </div>
    </div>
  }
}}

<export>
  app
</export>
```

In the HTML code, we use the `map` attribute to map the `js` variable to a `<span>` element. The `map()` method dynamically renders the mapped HTML based on the content of the `js` variable. Each item in the `js` array is rendered as a `<div>` element with the article details.

The output would be similar to the following:

<img alt="map output" src="https://user-images.githubusercontent.com/65188863/251594852-ff20d61e-f863-4189-9ec0-f98711a61f69.png" width="500">

By utilizing dynamic variable manipulation in Dox, you can seamlessly update your application's data and render it in real-time, providing an engaging user experience.