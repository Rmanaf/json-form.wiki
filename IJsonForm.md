The `IJsonForm` interface defines the properties and methods available for interacting with a JsonForm instance.

## Properties

### `IJsonForm::value`

The `value` getter returns the value associated with the current model. If no model is defined, it returns the entire data object.

**Returns:** `any` - The value associated with the current model, or the entire data object.

---

### `IJsonForm::body`

The `body` getter returns the HTML body element associated with the form.

**Returns:** `HTMLElement` - The HTML body element.

---

### `IJsonForm::model`

The `model` getter returns the current model name.

**Returns:** `string` - The current model name.

---

### `IJsonForm::ownerDocument`

The `ownerDocument` getter returns the document object associated with the form's body element.

**Returns:** `Document` - The owner document for the form body.

---

### `IJsonForm::data`

The `data` getter returns the internal data stored in the JsonForm instance.

**Returns:** `any` - The internal data object.

---

### `IJsonForm::json`

The `json` getter returns a JSON string representation of the internal data.

**Returns:** `string` - A JSON string representing the internal data.

---

### `IJsonForm::raw`

The `raw` getter returns the raw data stored in the JsonForm instance.

**Returns:** `any` - The raw data object.

## Methods

### `IJsonForm::find(...paths)`

Finds HTML elements within the form based on the provided paths.

**Parameters:**
- `...paths: string[]` - Paths to search for within the form.

**Returns:** `HTMLElement[] | undefined` - Matching HTML elements, or `undefined` if no elements are found.

---

### `IJsonForm::getLabel(path)`

Retrieves the label associated with a form field.

**Parameters:**
- `path: string` - The path of the form field.

**Returns:** `string` - The label associated with the specified form field.

---

### `IJsonForm::getType([element])`

Retrieves the type of a form element.

**Parameters:**
- `element?: HTMLElement | string` - The HTML element or path of the form element.

**Returns:** `string` - The type of the specified form element.

---

### `IJsonForm::getPath([element])`

Retrieves the path of a form element.

**Parameters:**
- `element?: HTMLElement | string` - The HTML element or path of the form element.

**Returns:** `string` - The path of the specified form element.

---

### `IJsonForm::getSection(key)`

Retrieves the section information for the provided section key.

**Parameters:**
- `key: string` - The section key to look up.

**Returns:** `ISectionElement | undefined` - The matching section element, or `undefined` if it is not found.

---

### `IJsonForm::getNodeByDataValue(key, value)`

Finds elements whose bound data matches the provided key/value pair.

**Parameters:**
- `key: string` - The data key to match.
- `value: unknown` - The expected value for the data key.

**Returns:** `HTMLElement[]` - Matching DOM elements.

---

### `IJsonForm::getNodeByDataKey(key)`

Finds elements associated with a specific data key.

**Parameters:**
- `key: string` - The data key to search for.

**Returns:** `HTMLElement[]` - Matching DOM elements.

---

### `IJsonForm::getParentSections(node, [level])`

Retrieves the parent section names for a node up to an optional nesting depth.

**Parameters:**
- `node: HTMLElement` - The DOM node to inspect.
- `level?: number` - Optional maximum parent depth to inspect.

**Returns:** `string[]` - The parent section names for the node.

---

### `IJsonForm::destroy()`

Destroys the JsonForm instance and cleans up resources.

**Returns:** `void`

---

### `IJsonForm::on(type, listener, [options])`

Registers an event listener for a specified event type.

**Parameters:**
- `type: string` - The type of event to listen for.
- `listener: EventListenerOrEventListenerObject` - The event listener to run when the event occurs.
- `options?: boolean | AddEventListenerOptions` - Optional settings for the event listener.

**Returns:** `IJsonForm` - The current JsonForm instance.

---

### `IJsonForm::dispatchEvent(type, [detail])`

Dispatches a custom event with optional data.

**Parameters:**
- `type: string` - The type of event to dispatch.
- `detail?: any` - Optional data to include in the event.

**Returns:** `void`

---

### `IJsonForm::set(o, v)`

Sets a configuration option.

**Parameters:**
- `o: string` - The name of the option to set.
- `v: any` - The value to set for the option.

**Returns:** `void`

---

### `IJsonForm::clear()`

Clears the form and resets it to its initial state.

**Returns:** `void`

---

### `IJsonForm::reset(model)`

Resets the form data for a specific model to its initial state.

**Parameters:**
- `model: string` - The model to reset.

**Returns:** `any` - The updated form data after resetting.

---

### `IJsonForm::hasModel()`

Checks whether the form has a defined model.

**Returns:** `boolean` - `true` if a model is defined; otherwise, `false`.

---

### `IJsonForm::update()`

Rebuilds the form based on the current data model. This clears existing input fields, checks the values for the current model, updates the form with new input fields, and dispatches an `updated` event.

**Returns:** `void`

---

### `IJsonForm::render()`

Renders the form and initializes its extensions.

**Returns:** `void`

---

### `IJsonForm::tidy()`

Removes rendered form body content, including preloaders and temporary UI elements.

**Returns:** `IJsonForm` - The current JsonForm instance.

---

### `IJsonForm::getElementData(element, ...properties)`

Retrieves stored data from an HTML element based on the specified properties.

**Parameters:**
- `element: any` - The element from which to retrieve data.
- `...properties: string[]` - The properties to retrieve from the element.

**Returns:** `any` - An object containing the retrieved data.

---

### `IJsonForm::setElementData(element, data)`

Stores data within an HTML element.

**Parameters:**
- `element: any` - The element to store data in.
- `data: Record<string, any>` - The data to store in the element.

**Returns:** `void`

---

### `IJsonForm::filterInputName(path)`

Filters and modifies the input name based on configured rules and options.

**Parameters:**
- `path: string` - The path used to determine the input name.

**Returns:** `string` - The modified input name.

---

### `IJsonForm::filterNewInputElement([dict])`

Builds and returns a new input element using the provided template data.

**Parameters:**
- `dict?: any` - Optional values used to customize the generated element.

**Returns:** `HTMLElement` - The created input element.

---

### `IJsonForm::filterSections(sections, [dict])`

Filters and transforms section definitions using the supplied template data.

**Parameters:**
- `sections: any` - The section definitions to process.
- `dict?: any` - Optional context values used during filtering.

**Returns:** `any` - The filtered section definitions.

---

### `IJsonForm::updateTarget()`

Updates the target element with form data.

**Returns:** `void`

---

### `IJsonForm::filterTargetValue(value)`

Filters the target value based on configured rules and options.

**Parameters:**
- `value: string` - The target value to filter.

**Returns:** `string` - The filtered target value.

---

### `IJsonForm::use(ext, ...args)`

Attaches and initializes a JsonForm extension.

**Parameters:**
- `ext: ExtensionConstructor<T>` - The constructor of the extension to attach.
- `...args: any[]` - Additional arguments to pass to the extension initialization.

**Returns:** `IJsonForm` - The JsonForm instance with the extension attached and initialized.

---

### `IJsonForm::get(ext)`

Retrieves an attached extension.

**Parameters:**
- `ext: ExtensionConstructor<T>` - The constructor of the extension to retrieve.

**Returns:** `T | undefined` - The extension instance if attached; otherwise, `undefined`.
