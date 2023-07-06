# Variable Array Manipulation

Dox provides two methods for manipulating arrays: `json.map()` and `map()`. These methods can be used within the component file, along with the `setVar` method for dynamic data management in your application's JavaScript file.

Let's explore the `json.map()` method first:

|return methods|     
| -------------|
| .class() - set elements class    |   
| .style()  - style elements   |   
| .id()     - set the id   | 
| [attribute="value"] - add attributes with values|  

```html
<var name="js">
[{
  "id": 1,
  "first_name": "Mack",
  "last_name": "Spring",
  "email": "mspring0@rambler.ru",
  "gender": "Male",
  "ip_address": "180.225.220.109"
}, {
  "id": 2,
  "first_name": "Zorah",
  "last_name": "Scottrell",
  "email": "zscottrell1@narod.ru",
  "gender": "Female",
  "ip_address": "221.65.48.164"
}, {
  "id": 3,
  "first_name": "Elfrieda",
  "last_name": "Comello",
  "email": "ecomello2@nbcnews.com",
  "gender": "Female",
  "ip_address": "29.106.86.201"
}, {
  "id": 4,
  "first_name": "Valeria",
  "last_name": "Kiln",
  "email": "vkiln3@twitter.com",
  "gender": "Female",
  "ip_address": "91.105.86.134"
}, {
  "id": 5,
  "first_name": "Jess",
  "last_name": "Hubbins",
  "email": "jhubbins4@sina.com.cn",
  "gender": "Female",
  "ip_address": "17.125.254.45"
}]
</var>

<app>
<div>
  {{json.map(js.first_name).return('li.class(text-sky-500)')}}
</div>
</app>
```

The above code demonstrates how to use `json.map()` to extract data from the `js` variable and return each item as an `<li>` element with the class "text-sky-500". This mapping and rendering occur at runtime, providing a seamless experience without waiting for the page to load.
 
The output would be:

```html
<div>
<li class="text-sky-500">Mack</li>
<li class="text-sky-500">Zorah</li>
<li class="text-sky-500">Elfrieda</li>
<li class="text-sky-500">Valeria</li>
<li class="text-sky-500">Jess</li>
</div>
```
 `json:map()` also allows you to pass [Array Methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
 ex: `json.map(js.first_name.filter(first_name => first_name.length > 20))`
By leveraging the power of `json.map()`, you can easily manipulate and render array data in your Dox application.

Now, let's explore the `map()` method.

`map()` is a var manipulation method that allows for advanced data setting. It enables you to set multiple elements and derive multiple values from arrays. This is particularly useful for applications that work with large datasets or require faster real-time manipulation.

Here's an example:

```html
<var name="js">
[{
  "id": 1,
  "first_name": "Mack",
  "last_name": "Spring",
  "email": "mspring0@rambler.ru",
  "gender": "Male",
  "ip_address": "180.225.220.109"
}, {
  "id": 2,
  "first_name": "Zorah",
  "last_name": "Scottrell",
  "email": "zscottrell1@narod.ru",
  "gender": "Female",
  "ip_address": "221.65.48.164"
}, {
  "id": 3,
  "first_name": "Elfrieda",
  "last_name": "Comello",
  "email": "ecomello2@nbcnews.com",
  "gender": "Female",
  "ip_address": "29.106.86.201"
}, {
  "id": 4,
  "first_name": "Valeria",
  "last_name": "Kiln",
  "email": "vkiln3@twitter.com",
  "gender": "Female",
  "ip_address": "91.105.86.134"
}, {
  "id": 5,
  "first_name": "Jess",
  "last_name": "Hubbins",
  "email": "jhubbins4@sina.com.cn",
  "gender": "Female",
  "ip_address": "17.125.254.45"
}]
</var>

<div map="js">
  <h1 class="text-2xl">Email list</h1>
</div>

{{
  map(js).return() {
    <div>
      <input readonly value="{js.email}" class="input input-bordered border-slate-400 rounded mt-2">
    </div>
  }
}}
```
> Returns

<img alt="output of .map()" src="https://github.com/MalikWhitten67/html-dox/assets/65188863/39eb00c1-2421-44ef-8e9b-76ed90f26cb6" width="300">

In the example above, the `map()` method is used to set the returned HTML with the desired contents of the JSON object. The HTML is mapped to the element with the `map` attribute, and the interpolated element's value is changed to the value of the current element. This approach allows for efficient manipulation and rendering of multiple values without the need for multiple manipulations.

By leveraging the power of `map(varName)`, you can easily manage and render array data in your Dox application in real-time.
The return portion allows for array manipulation such as `filter()` `reverse()` etc [Arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)

# Dynamic Variable Manipulation

Dox allows you to change variables I mean what if we did not allow you to your app will only have predefined json that tbf is pretty boring - which is why the method `dox.setVar(variable, json )` was introduced it allowed you to change the data of the variable and edit it similar to react state hooks and real time data management - this also has 0 blocking time to your application and is rendered before execution of the route 

> Example

```js
const app = new Router()
app.get('/', (req)=>{
  console.log('home')
  
  dox.querySelector("[map]").html('<span class="loading loading-lg mx-auto flex justify-center h-screen "></span>')
  fetch('https://newsapi.org/v2/everything?domains=cnn.com&apiKey={no-u-cant-have-it :}')
  .then((response) => {
    return response.json();
  })
  .then((myJson) => {
  
  
    dox.setVar('js',myJson.articles) // 100 articles
  }) 
     
 
})
app.route()
```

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

Output:

<img alt="map output" src="https://github.com/MalikWhitten67/html-dox/assets/65188863/ff20d61e-f863-4189-9ec0-f98711a61f69" width="500">

<img alt="map output fullview" width="500" src="https://github.com/MalikWhitten67/html-dox/assets/65188863/4abb5290-4bc9-46b8-91dd-89e62554e68b">
