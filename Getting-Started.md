## Installation

Choose one of the following options to install the package:

### Install via NPM

```bash 
npm install @rmanaf/json-form
```

### From CDN

Add the following script tag within the `<head>` tag of your HTML document:

```html 
<script src="//cdn.jsdelivr.net/npm/@rmanaf/json-form@latest/dist/json-form.js" 
   integrity="sha384-xxxxx"
   crossorigin="anonymous" ></script>
```

Replace the integrity value with the value from the following table that matches the file `src`.

#### JsonForm `v1.1.1` SRI Table 

| File | Integrity |
| --- | --- |
| `dist/json-form.js` | `sha384-LoG6rBBBDMEMORy2OlMtoZhFq2pSKRudjOeBocGCfLkeahBhubW5zNB7jzVztXbg` |
| `dist/extensions/modifiers.es.js` | `sha384-26vq+EQx9i3u4+R8Ly8Zt7gU3vER4l/leQVSWZc3nLbMEu94Se2vbi0LmI9XrLf/` |
| `dist/extensions/modifiers.js` | `sha384-wBcG2fQMkqVIIxAhrfjamLF5sU4y5aPdyM6f0Og13Hivo66QWSdtYOIPv0I0mqbR` |
| `dist/extensions/validators.es.js` | `sha384-3bc+oyeMHXzJeBp7mcHlYWEAgmffLu7genQfsfDDeWrvQgCcUQW23ehlqgRkO48h` |
| `dist/extensions/validators.js` | `sha384-Eet2JoMAhEnEhyQsbS4gYyHbP7FzTo3UT5yN2Cnt0Jp8CWa3I6rcInd9YUFcvbzJ` |
| `dist/json-form.bundle.es.js` | `sha384-NKreLztY7BWQHg6dpJkGcmpH0POhaM4cHSNrk/wYMwd7mqs99oCutXnML2ku1Xwk` |
| `dist/json-form.bundle.js` | `sha384-2Rcbfhj1i3neoIX6mnDBurYZXPaWgOAhIP6dN4IlPxNKFjF6yVDHieE39wJnG6ou` |
| `dist/json-form.es.js` | `sha384-VSRIzzLU0M3LKPCc3EMuRht3pZ5esEKq3SGenO4kXjCw/9wOJtvwhHcY1lxakL7x` |
| `dist/templates/bs5.es.js` | `sha384-I6jTONfDiNektlLXmnfulhmYBU8OBwfIvKw/rwOWETZUvU+T+l57/Tyr4RlOv599` |
| `dist/templates/bs5.js` | `sha384-g9f7CaMKfumHd7qaFfrRpAZTzIzUkQPPirHJMMgLTBQYfkDzuu56gVmtT0xU/2rZ` |


## Usage

To get started with JSON Form Generator, use `JsonForm.create` or `JsonForm.asyncCreate` to create a new instance.

```js
JsonForm.create(data: string | object, options?: object, target?: string);
```

*   `data`: A JSON string or an object.
    ```js 
    // Create an instance using a JSON string:
    const editor_1 = JsonForm.create('{ "key": "value" }');

    // Create an instance using an object:
    var data = { "key": "value" }; 
    const editor_2 = JsonForm.create(data);
    ```

*   `options`: An object that supports properties for customizing the form generation process:
    
    *   `body`: (HTMLElement, default: `document.body`) The element to which the form content will be appended.
        
    *   `model`: (string, default: " ") Specifies which subset of the input data to use for form generation. You can create multiple JSON Form Generator instances with different models from a single object.
        
    *   `exclude`: (string\[\], default: \[\]) Paths that should not be included in the form. Paths can be strings or regular expressions. For example: `data.model.property` or `/.+/`.
        
    *   `labels`: (object, default: {}) Labels associated with each field. If you are using templates, use the `{{label}}` variable to display the label.
        
    *   `sections`: (object, default: {}) Groups fields into sections. Each section uses the section name as the key and an object as the value. The value supports the following properties:
        
        *   `children`: (string\[\], default: \[\]) Paths that will be grouped in this section. For example: `data.model.property` or `/.+/`.
            
        *   `template`: (string, default: "section") The node name for this section, such as `tr`, or an HTML string, such as `<tr></tr>`.
            
        *   `repeat`: (boolean, default: false) If true, the section is repeated for each child.
            
        *   `merge`: (boolean, default: false) For arrays of objects, all properties of each object are placed in this section.
            
    *   `types`: (object, default: {}) The type used for each input. By default, the input type is based on the property type. For example, a `string` property creates `<input type="text"/>`, a `number` property creates `<input type="number"/>`, and a `boolean` property creates `<input type="checkbox"/>`. Use the `{{inputType}}` variable to insert the input type into a template.
        
    *   `attributes`: (object, default: {}) Attributes for each input. For example, use the `placeholder` attribute to set an input placeholder.
        
    *   `templates`: (object, default: {}) Template IDs to use for fields. For example:
        
        ```js
        const options = {     
              templates: {         
                    "data.path.to.property": "template-id"     
              } 
        }
        ```

        Templates let you customize the form's appearance. Here is an example:

        ```js
        <template id="template-id">
             <input id="{{id}}" type="{{inputType}}" placeholder="Enter a value...">
        </template>
        ```

        This template defines an input element with a placeholder. The `{{id}}` and `{{inputType}}` variables are replaced with the generated ID and input type.

    *   `meta`: (object, default: {}) Defines additional variables for templates. A meta value can be a function.
        
        ```js
        const options = {
             meta: {
                  "path.to.property": {
                      "metaName": "metaValue"
                  },
                  "foo.bar": {
                     "path": (args) => {
                         // args.id is the element ID.
                         // args.inputType is the input type. (text, number, password, checkbox, and so on.)
                         // args.type is the property type.
                         // args.label is the input label.
                         // args.value is the current value of the input.
                         // args.path is the property path.
                         return args.path;
                     }
                  }
             } 
        }
        ```
        
    *   `events`: (object, default: { "_" : "keyup keypress blur change", "_\-number" : "keyup keypress blur change mouseup" }) Input events. You can define custom events for specific inputs.
        
*   `target` (optional): JSON Form Generator automatically prints the form values in the target element. You can use this for debugging or for sending JSON through a form.
