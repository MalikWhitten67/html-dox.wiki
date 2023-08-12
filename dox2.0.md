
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
4. 😄 You're done! Now start templating!

## Configuration

You can set up configuration for your workflow in Dox by using a tag in your `index.html` page:

```html
<meta doxconfig path="/dox2.0/config.json" hotload="true || false">
```

### Config API

### * hotload
`hotload` allows you to skip browser caching and fetch the latest version of your config file.

### * config.dox
`config.dox` allows you to set the root element to which Dox renders:

```json
"dox": {
    "root": "#app"
}
```

### * config.sanitizer

`config.sanitizer` allows you to sanity check your HTML template or utilize `useSanitize` to sanitize specific strings. Customize how Dox sanitizes your page:

```json
"sanitizer": {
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

Avoid setting `sanitizer.active` to true if you are sanitizing pages with inline JS.
[Sanitizer API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API)

### * config.typeEngine

`config.typeEngine` allows you to active the dox type safety processor in which adds type safety to both variables and functions

> This is still in beta and most features you would want are soon to be implemented!

```json
"typeEngine": {
    "active": true
}
```

### * config.emojiEngine

`config.emojiEngine` allows you to process emojis in your application using custom expressions 

```json
"emojiEngine":{
      "active": true,
      "emojis":{
        ":slant:":"<svg xmlns=\"http://www.w3.org/2000/svg\" fill=\"none\" viewBox=\"0 0 24 24\" stroke-width=\"1.5\" stroke=\"currentColor\" class=\"w-6 h-6\"><path stroke-linecap=\"round\" stroke-linejoin=\"round\" d=\"M19.5 4.5l-15 15m0 0h11.25m-11.25 0V8.25\" /></svg>",
        ":sad:":":(",
        ":cool:": "https://www.reshot.com/preview-assets/icons/ZVKND4XHF5/shock-ZVKND4XHF5.svg"
      }
    }
```

### * config.logs

`config.logs` Allows you to log the output of dox processors 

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


In this example, the dynamic state engine tracks the changes to the `count` variable. When the `increment` function is called, the `setState` function updates the state and triggers a re-render of the template. This leads to real-time updates in the displayed count without requiring manual intervention.

 


## Examples

 

 