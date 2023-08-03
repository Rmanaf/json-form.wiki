Usage - Getting Started with JSON Form Generator
------------------------------------------------

To get started with JSON Form Generator, you can use the `JsonForm` constructor to create a new instance. The constructor takes three parameters:

```js
new JsonForm(data: string | object, options?: object, target?: string);
```

*   `data`: This can be either a JSON string or an object containing the data that you want to use for form generation.
    ```js 
    // For example, you can create an instance using a JSON string:
    const editor_1 = new JsonForm('{ "key": "value" }');

    // Or you can create an instance using an object:
    var data = { "key": "value" }; 
    const editor_2 = new JsonForm(data);
    ```

*   `options`: The `options` parameter is an object that supports various properties to customize the form generation process. The available options are:
    
    *   `body`: (HTMLElement, default: `document.body`) The element to which the form content will be appended.
        
    *   `model`: (string, default: " ") The model specifies which subset of the input data to use for form generation. So, you can create multiple instances of the JSON Form Generator with different models from a single object. By specifying different models, you can generate forms containing specific subsets of the data, tailoring each form to suit different requirements.
        
    *   `exclude`: (string\[\], default: \[\]) Paths that should not be included in the form can be specified using strings or regular expressions. (e.g. data.model.property or /.+/)
        
    *   `labels`: (object, default: {}) A list of labels associated with each field. If you are using templates, you can use the `{{label}}` variable to display the label.
        
    *   `sections`: (object, default: {}) You can use the `sections` property to group fields. The section list contains the section name as the key and an object as the value that supports the following properties:
        
        *   `children`: (string\[\], default: \[\]) A list containing paths that will be grouped in this section. (e.g. data.model.property or /.+/)
            
        *   `template`: (string, default: "section") The node name of this section. (e.g. tr) or HTML string (e.g. `<tr></tr>`).
            
        *   `repeat`: (boolean, default: false) If true, the section will be repeated for each child.
            
        *   `merge`: (boolean, default: false) For arrays of objects, all the properties of each object will be placed in this section.
            
    *   `types`: (object, default: {}) The type that will be used for the input. By default, the input type is associated with the property type. For example, for a property type of "string", the output will be `<input type="text"/>`, for "number" it will be `<input type="number"/>`, and for "boolean" it will be `<input type="checkbox"/>`. You can use the `{{inputType}}` variable to put the input type in the template.
        
    *   `attributes`: (object, default: {}) The list of attributes for each input. For example, you can use the `placeholder` attribute to set the placeholder for an input.
        
    *   `templates`: (object, default: {}) List of template IDs to use for the fields. For example:
        
        ```js
        const options = {     
              templates: {         
                    "data.path.to.property": "template-id"     
              } 
        }
        ```

        You can use templates to customize the form's appearance. Here is an example template:

        ```js
        <template id="template-id">
             <input id="{{id}}" type="{{inputType}}" placeholder="Enter a value...">
        </template>
        ```

        This template defines an input element with a placeholder. The `{{id}}` and `{{inputType}}` variables will be replaced by the actual ID and input type when the form is generated.

    *   `meta`: (object, default: {}) To define more variables for use in templates, you can use the `meta` attribute. The meta value can be a function.
        
        ```js
        const options = {
             meta: {
                  "path.to.property": {
                      "metaName": "metaValue"
                  },
                  "foo.bar": {
                     "path": (args) => {
                         // args.id is the element ID.
                         // args.inputType is the input type. (text, number, password, checkbox, etc.)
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
        
    *   `events`: (object, default: { "_" : "keyup keypress blur change", "_\-number" : "keyup keypress blur change mouseup" }) The input events. You can define custom events for specific inputs.
        
*   `target` (optional): Json Form Generator will automatically print the form values in the target element. You can use it for debugging or sending JSON through a form.

***

Methods
-------

### JsonForm::update() : void

Regenerates the form using the current data.

### JsonForm::destroy() : void

It can be used to destroy the form (All fields will be removed).

### JsonForm::data() : any

Returns the current data.

### JsonForm::raw() : any

Returns the original data (the initial data).

### JsonForm::reset( model: string = "" ) : any

Resets the data to the initial state. If a model is provided, it will only reset the data corresponding to that model.

### JsonForm::resetAll() : any

Resets all data to the initial state.

### JsonForm::addEventListener( type: string, listener: EventListenerOrEventListenerObject, options?: boolean | AddEventListenerOptions ) : void

Attaches an event handler to the form.

### JsonForm::model() : string

Returns the model.

### JsonForm::hasModel() : boolean

Checks if the model is set.

***

Events
------

### init

Fires when the form is initialized.

### json-form.update

Fires when the form is regenerated using the current data.

### json-form.update.data

Fires when there are changes in the data used for form generation.

### json-form.update.target

Fires when there are changes in the target element where the form content is being printed.

***

Filters
-------

### JsonForm::updateTarget( value: string ): string

Use this filter when you need to change the value that is placed on the target element where the form content is being printed. This allows you to customize the output value displayed in the target element.

### JsonForm::updateData( args: { path, value, type } ): any

Use this filter when you want to manipulate data values during form generation. The `args` parameter is an object that contains the following properties:

*   `path`: The path of the data property being processed.
*   `value`: The current value of the data property.
*   `type`: The type of the data property.

By utilizing this filter, you can modify the data values dynamically before they are used to generate the form, allowing for advanced data manipulation.

--------------

With this guide, you should now be able to get started with JSON Form Generator and create dynamic forms based on your JSON data. Happy form generation!