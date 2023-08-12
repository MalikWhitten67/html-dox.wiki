
# Welcome to Dox 2.0 Wiki

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Dox Api](#dox-api-overview)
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

## Dox API Overview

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


## Examples

 

 