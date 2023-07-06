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

![Output Example](https://github.com/MalikWhitten67/html-dox/assets/65188863/d28e8673-4e7b-4cfe-b09a-95a9a9a15e2d)


By leveraging the power of `json.map()`, you can easily manipulate and render array data in your Dox application.

Next, let's explore the `var:map()` method.

`map()` is a var manipulation method that allows for advanced data setting it allows you to  set multiple elements and derive multiple values from arrays this is useful for large dataset applications and or apps that need faster realtime manipulation!  
