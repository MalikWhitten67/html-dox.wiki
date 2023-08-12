
# Welcome to Dox 2.0 Wiki

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Dox Api](#dox-processor-api-overview)
- [Code Examples](#examples)

## Introduction

Dox 2.0 is a complete rewrite from previous versions of Dox! Expect the following improvements:

1. **Better Performance:** Previous Dox was highly main thread intensive when handling JavaScript expressions. With Dox 2.0's function-oriented approach, there's no need to extract and then execute them.
2. **Customizability:** Each addition to the Dox API that manipulates your app's templates can be turned off via your config file.
3. **Security/Patch Updates:** Each version going forward will receive 3 months of security/patch updates if issues are prevalent.

## Getting Started

1. Add Dox to your page: [Install Dox](https://github.com/MalikWhitten67/html-dox/wiki/Getting-started)
2. Define imports - these are top-level imports; ideally, anything that manipulates or uses Dox:
    ```html
    <meta imports="./components/test.html, ./app.js">
    ```
3. Set your config file:
    ```html
    <meta doxconfig path="/dox2.0/config.json" hotload="true">
    ```
    [Learn More](#config-api)

4. Add dom and router.js

```js
//importedfile.js

 
 
import Router from "./router/router.js"
const app = new Router('/')
app.use('/')
app.get('/', (req, res) => {
    res.return()
    res.render('index')
})
app.on('/', (req, res) => {
    res.return()
    res.render('index')
})
```

```html
<script execute>
    import './dom/dom.js'

    $('*').then((card) => {
        card.queryAll('card').forEach((card) => {
            card.style.backgroundColor = 'red';
        })
    })
</script>
```
 
 
4. 😄 You're done! Now start templating!

## Configuration

You can set up configuration for your workflow in Dox by using a tag in your `index.html` page:

```html
<meta doxconfig path="/dox2.0/config.json" hotload="true || false">
```

### Config API

### * hotload
`hotload` allows you to skip browser caching and fetch the latest version of your config file.

### * config.Dox
`config.Dox` allows you to set the root element to which Dox renders:

```json
"Dox": {
    "root": "#app"
}
```

### * config.Sanitizer

`config.Sanitizer` allows you to sanity check your HTML template or utilize `useSanitize` to sanitize specific strings. Customize how Dox sanitizes your page:

```json
"Sanitizer": {
    "active": false,
    "useSanitizer": {
        "active": true
    },
    "allowElements": [""],
    "blockElements": ["div"],
    "allowAttributes": [],
    "dropAttributes": [],
    "allowCustomElements": true,
    "allowComments": true
}
```

Avoid setting `Sanitizer.active` to true if you are sanitizing pages with inline JS.
[Sanitizer API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API)

### * config.TypeChecking

`config.TypeChecking` allows you to active the dox type safety processor in which adds type safety to both variables and functions

> This is still in beta and most features you would want are soon to be implemented!

```json
"TypeChecking": {
    "active": true
}
```

### * config.Emoji

`config.emojiEngine` allows you to process emojis in your application using custom expressions 

```json
"Emoji":{
      "active": true,
      "emojis":{
        ":slant:":"<svg xmlns=\"http://www.w3.org/2000/svg\" fill=\"none\" viewBox=\"0 0 24 24\" stroke-width=\"1.5\" stroke=\"currentColor\" class=\"w-6 h-6\"><path stroke-linecap=\"round\" stroke-linejoin=\"round\" d=\"M19.5 4.5l-15 15m0 0h11.25m-11.25 0V8.25\" /></svg>",
        ":sad:":":(",
        ":cool:": "https://www.reshot.com/preview-assets/icons/ZVKND4XHF5/shock-ZVKND4XHF5.svg"
      }
    }
```
### * config.Markdown

`config.Markdown` allows you to enable the built in markdown parser

### * config.Logs

`config.Logs` Allows you to log the output of dox processors 

```json
"logs":true
```


## Dox Processor API Overview

### Sanitizer Engine

In Dox, the sanitizer engine utilizes the [Sanitization API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API) to sanitize the entire template of a page. When enabled, the engine removes any script tags or potentially malicious code, ensuring that a clean and safe string is returned. This feature is valuable for preventing cross-site injection attacks and ensuring that production-ready pages delivered to clients are free from malicious elements or unwanted scripts.

**Example:**

Consider the following template:

```html
<script execute>
console.log('hello world')
</script>
<h1> Is this a safe page?</h1>
${1 + 1 > 2 ? '<p>yes</p>' : '<p> no </p>' } <!-- JS expression that runs in the page template function -->
```

In this example, the template is potentially unsafe due to the presence of JavaScript code. The sanitizer engine detects this and takes appropriate action to make the template safe for rendering.

background

```js
 if(window.Sanitizer && window.config  && window.config.sanitizer && window.config.sanitizer.active){
      console.warn('Sanitizer is active - please disable to enable client execution')
      let sanitizer = new Sanitizer();
      let unsanitized_string = await template();
      doc.body.setHTML(unsanitized_string, { sanitizer });
   }
```

### Dynamic State Engine

Dox employs a dynamic state engine to facilitate seamless rerendering when a variable undergoes changes. This mechanism ensures reactivity across your webpage, addressing issues that were prevalent in earlier Dox versions.

Consider the following example:

```html
<div>
    <script>
        let count = 0;

        async function increment() {
            setState('count', ++count); // Rerendering occurs every time 'increment' is called
        }
    </script>
    <p>{{count}}</p> <!-- Display the state variable -->
    <button onclick="increment()">Increment</button>
</div>
```

In this example, the dynamic state engine tracks the changes to the `count` variable. When the `increment` function is called, the `setState` function updates the state and triggers a re-render of the template. This leads to real-time updates in the displayed count without requiring manual intervention.


background

```js
   // initialize all variables 

   var variableRegex = /let\s+(\w+)\s*=\s*([\s\S]*?)(?:;|$)/g;
   var variables = {};
   var match;
 
   // Collect variables and their values
   while ((match = variableRegex.exec(data.html)) !== null) {
     var name = match[1];
     var value = match[2];
 
     // Evaluate the value if it's not a state
     if (!window.states[name]) {
       if (value.startsWith('fetch')) {
         // Handle fetch asynchronously and set the value
         value = await new Function(`return ${value}`)();
       } else {
         value =  new Function(`return ${value}`)();
       }
 

     
       window.states[name] = value;
       window[name] = value;
       sessionStorage.setItem('states', JSON.stringify(window.states));
     } else {
       value = window.states[name]; // Use the stored state value
     }
 
     variables[name] = value;

     for (var variable in variables) {
     data.html = data.html.replaceAll(new RegExp(`{{${variable}}}`, 'g'), variables[variable]);
   }



 

   // once page is completely done listen for changes if changes occur update template

   var variableRegex = /let\s+(\w+)\s*=\s*([\s\S]*?)(?:;|$)/g;
    var match;

    while ((match = variableRegex.exec(template.func())) !== null) {
      var stateName = match[1];
      effectOnStateChange(stateName, function (newValue) {
        window.states[stateName] = newValue;
        sessionStorage.setItem('states', JSON.stringify(window.states));
        renderTemplate(template.name);
      });
    }
```


 

 ### Type Engine Processor

Dox incorporates a powerful built-in type engine that empowers you to utilize interfaces as type constructors and types within function parameters. This feature introduces a higher level of type safety to your Dox codebase.

Let's delve into an example to illustrate the concept:

```html
<script>
    let count = 0; // Valid
    let count = 'hello world'; // Invalid
    
    async function call(name: String, age: Number) {
       console.log('Hello ' + name, age);
    }
</script>
<script types>
    interface call {
        type: Function,
        isUsed: true,
        params: ['name', 'age']
    }
    
    interface count {
        type: Number,
        isUsed: true
    }
</script>
```

In this example, we've defined a function within the script. The function parameters (`name` and `age`) have associated types specified using TypeScript-like syntax. We then proceed to define the types for both the function and the variable. The `isUsed` attribute informs the engine that we want to perform type checks to ensure that the actual types match the expected types.

Now, let's consider calling the function:

```html
<button onclick="call('world', 20 + 'yo')"></button> <!-- Valid ✔️ -->
<button onclick="call(200, 'I am 20 years old')"></button>
<!-- Type Error 🔴 | name: expected type String, got type Number
age: expected type Number, got type String -->
```

In this example, the type engine checks the types of the function parameters during the button's `onclick` event. If there's a type mismatch, it generates a clear error message, enhancing code correctness and helping you catch potential issues at an early stage.
 

background:

```js
// handleTypes

 let doc = parser.parseFromString(data, 'text/html');
   let scripts = doc.querySelectorAll('script[types]');
   
   // Create a map to store type definitions
   const typeDefinitions = new Map();

   scripts.forEach(function (script) {
      let s = script.innerHTML;
      let interfaceRegex = /interface\s+(\w+)\s*{([\s\S]*?)\s*}\s*(?=\n|<|;|$)/g;
      
      while ((match = interfaceRegex.exec(s)) !== null) {
         let interfaceName = match[1];
         let interfaceBody = match[2];

         // Parse interface body into an object
         let typeDefinition = {};
         interfaceBody.split(',').forEach(function (line) {
            let [key, value] = line.split(':').map(part => part.trim());
            typeDefinition[key] = value;
             
         });

         typeDefinitions.set(interfaceName, typeDefinition);
      }
   });

   typeDefinitions.forEach(function (typeDefinition, interfaceName) {
      const value = window[interfaceName];
       
     if(typeDefinition.isUsed === "false"){
      return
     }
      if(typeDefinition.type === 'Function'){
         window.types[interfaceName] = typeDefinition;
         return
      }
      validateType(value, typeDefinition.type);
      window.types[interfaceName] = typeDefinition;
   });

// validate types

 if(window.config.logs === "true"){
      console.log('🛠️ Type engine Active')
   }
   if (expectedType === 'Function'){
       return;
   }
   if (expectedType === 'Array') {
      if (!Array.isArray(value)) {
         throw new Error(`Type mismatch. Expected array but got ${typeof value}`);
      }
   } else if (expectedType === 'Number') {
      if (typeof value !== 'number' || isNaN(value)) {
         throw new Error(`Type mismatch. Expected number but got ${typeof value}`);
      }
   } else if (typeof value !== expectedType.toLowerCase()) {
      throw new Error(`Type mismatch. Expected ${expectedType} but got ${typeof value}`);
   }
   if(window.config.logs === "true"){
      console.log('😴 Type engine Sleeping')
   }

 // handleFunction

let func = new Function(`
           return async function ${name}(${args || ''}) {
               ${body}

               if (window.config.typeEngine.active && window.types['${name}'] && window.types['${name}'].isUsed === 'true'
                   && window.types['${name}'].params.length > 0
               ) {
                   let params = Array.from(arguments);
                   let paramTypes = ${JSON.stringify(paramTypes)};

                   for (let i = 0; i < params.length; i++) {
                       let param = params[i];
                       if (window.types['${name}'].params.includes(Object.keys(paramTypes)[i])) {
                           let type = paramTypes[Object.keys(paramTypes)[i]];

                           if (type) {
                               validateType(param, type);
                           }
                       }
                   }
               }
           }
       `)();

```

 ### Emoji Processing Engine

Dox introduces an Emoji Processing Engine that enhances your workflow by allowing you to write emojis using custom aliases instead of unicode characters. This feature not only streamlines emoji usage but also provides the capability to parse strings for emojis, resulting in a more versatile and expressive experience.

Here's how you can leverage this engine:

1. **Emoji Alias Usage**: Instead of using unicode emojis, employ custom aliases to represent emojis. Dox's Emoji Processing Engine will automatically convert these aliases into the desired emoji representations. For instance:

   ```html
   <div>
      :slant: :sad: :cool:
   </div>
   ```

   The engine will replace `:slant:` with an SVG representation, `:sad:` with a sad face emoticon, and `:cool:` with a custom SVG image.

2. **Configuration**: To enable the Emoji Processing Engine, modify your `config.json` file as follows:

   ```json
   "Emoji": {
      "active": true,
      "emojis": {
         ":slant:": "<svg xmlns=\"http://www.w3.org/2000/svg\" ... />",
         ":sad:": ":(",
         ":cool:": "https://www.reshot.com/preview-assets/icons/ZVKND4XHF5/shock-ZVKND4XHF5.svg"
      }
   }
   ```

By setting `active` to `true`, you allow the engine to parse your custom emoji aliases as well as Dox's default emojis. The `emojis` dictionary defines the mappings between aliases and their corresponding representations, whether they are SVGs, emoticons, or images.

3. **Additional Functionality**: The engine also offers the `useEmoji('string with emojis')` function, allowing you to parse strings containing emoji aliases and generating output text with emoji representations.

 

background:

```js
let userEmojis = window.config.Emoji.emojis ? window.config.Emoji.emojis : {};
   let emojis = {...defaults, ...userEmojis};
   
   let doc = parser.parseFromString(html, 'text/html');
   let c = doc.body;
   let h = c.innerHTML;
   for (const emoji in emojis) {
      if(!emoji.startsWith(':') || !emoji.endsWith(':')){
         throw new Error('Emoji must be in the format :emoji:')

      }
      if (Object.hasOwnProperty.call(emojis, emoji)) {
        let value = emojis[emoji];
          // set to an img element if a path
          if(value.startsWith('http') || value.startsWith('www') || value.startsWith('./')){
            value = `<img src="${value}" width="32px" height="32px" />`
          }
         h = h.replaceAll(emoji, value);
      }
   }
   c.innerHTML = h;
```

### Markdown Engine

Dox introduces a Markdown Processing Engine that revolutionizes your workflow by enabling you to compose markup using Markdown syntax. This enhancement proves particularly useful for creating blog sites and other content-rich platforms more efficiently.

Here's how to get started with the Markdown Engine:

1. **Configuration**: To enable the Markdown Processing Engine, update your `config.json` file as follows:

   ```json
   "Markdown": {
      "active": true
   }
   ```

   By setting `active` to `true`, you initiate the engine, allowing it to parse any Markdown content within your pages and imported components.

2. **Writing Markdown**: With the engine enabled, you can directly write Markdown within your Dox-powered pages or components. The engine will automatically render and convert Markdown syntax into corresponding HTML elements. For instance:

   ```markdown
   <div>
   # Hello world
   ## This is an h2 element
   **This is strong**
   *This is italicized*
   </div>
   ```

   The engine will process the Markdown content and transform it into HTML elements, providing you with a concise and intuitive way to structure your content.

3. **Completion**: Once you've written your Markdown content, you're all set! The engine takes care of the conversion process, letting you focus on creating compelling and informative content.

 
## Examples

 

 