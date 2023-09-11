# Methods

The `IJsonForm` interface defines the methods available for interacting with a JsonForm instance.

## Getters

### `IJsonForm::value`

The 'value' getter retrieves the value associated with the current model. If no model is defined, it returns the entire data object.

**Returns:** `any` - The value associated with the current model or the entire data object.

---

### `IJsonForm::body`

The 'body' getter returns the HTML body element associated with the form.

**Returns:** `HTMLElement` - The HTML body element.

---

### `IJsonForm::model`

The 'model' getter returns the current model name.

**Returns:** `string` - The current model name.

---

### `IJsonForm::ownerDocument`

The 'ownerDocument' getter retrieves the document object associated with the owner of the form's body element.

**Returns:** `Document` - The document object associated with the owner of the form's body element.

---

### `IJsonForm::data`

The 'data' getter returns the internal data stored in the class instance.

**Returns:** `any` - The internal data object.

---

### `IJsonForm::json`

The 'json' getter returns a JSON string representation of the internal data.

**Returns:** `string` - A JSON string representing the internal data.

---

### `IJsonForm::raw`

The 'raw' getter returns the raw data stored in the class instance.

**Returns:** `any` - The raw data object.

## Methods

### `IJsonForm::find(...paths)`

Finds HTML elements within the form based on provided paths.

**Parameters:**
- `...paths` - An array of paths to search for within the form.

**Returns:** `HTMLElement[] | undefined` - An array of HTML elements that match the provided paths.

---

### `IJsonForm::getLabel(path)`

Retrieves the label associated with a form field based on its path.

**Parameters:**
- `path` - The path of the form field.

**Returns:** `string` - The label associated with the specified form field.

---

### `IJsonForm::getType([element])`

Retrieves the type of a form element.

**Parameters:**
- `[element]` - The HTML element or path of the form element.

**Returns:** `string` - The type of the specified form element.

---

### `IJsonForm::getPath([element])`

Retrieves the path of a form element.

**Parameters:**
- `[element]` - The HTML element or path of the form element.

**Returns:** `string` - The path of the specified form element.

---

### `IJsonForm::destroy()`

Destroys the JsonForm instance, cleaning up resources.

---

### `IJsonForm::on(type, listener, [options])`

Registers an event listener for a specified event type.

**Parameters:**
- `type` - The type of event to listen for.
- `listener` - The event listener to execute when the event occurs.
- `[options]` - Optional settings for the event listener.

---

### `IJsonForm::dispatchEvent(type, [detail])`

Dispatches a custom event with optional data.

**Parameters:**
- `type` - The type of the event to dispatch.
- `[detail]` - Optional data to include in the event.

---

### `IJsonForm::set(o, v)`

Sets a configuration option.

**Parameters:**
- `o` - The name of the option to set.
- `v` - The value to set for the option.

---

### `IJsonForm::clear()`

Clears the form, resetting it to its initial state.

---

### `IJsonForm::hasModel()`

Checks if the form has a defined model.

**Returns:** `boolean` - True if a model is defined, false otherwise.

---

### `IJsonForm::update()`

Updates the form with current data and triggers associated events.

---

### `IJsonForm::getElementData(element, ...properties)`

Retrieves stored data from an HTML element based on specified properties.

**Parameters:**
- `element` - The HTML element from which to retrieve data.
- `...properties` - The properties to retrieve from the element.

**Returns:** `any` - An object containing the retrieved data.

---

### `IJsonForm::setElementData(element, data)`

Stores data within an HTML element.

**Parameters:**
- `element` - The HTML element to store data in.
- `data` - The data to store in the element.

---

### `IJsonForm::filterInputName(path)`

Filters and modifies the input name based on specified rules and options.

**Parameters:**
- `path` - The path used to determine the input name.

**Returns:** `string` - The modified input name.

---

### `IJsonForm::updateTarget()`

Updates the target element with form data.

---

### `IJsonForm::filterTargetValue(value)`

Filters the target value based on specified rules and options.

**Parameters:**
- `value` - The target value to filter.

**Returns:** `string` - The filtered target value.

---

### `IJsonForm::pathIncludes(path, paths, [type], [checkAncestors])`

Checks if a path is included in a list of paths, optionally considering ancestors.

**Parameters:**
- `path` - The path to check for inclusion.
- `paths` - The list of paths to compare against.
- `[type]` - (Optional) The type of path.
- `[checkAncestors]` - (Optional) Indicates whether to check ancestors.

**Returns:** `any` - True if the path is included, false otherwise.

---

### `IJsonForm::use(ext, ...args)`

Attaches and initializes a JsonForm extension.

**Parameters:**
- `ext` - The constructor of the extension to attach.
- `...args` - Additional arguments to pass to the extension's initialization.

**Returns:** `IJsonForm` - The JsonForm instance with the extension attached and initialized.

---

### `IJsonForm::get(ext)`

Retrieves an attached extension.

**Parameters:**
- `ext` - The constructor of the extension to retrieve.

**Returns:** `T | undefined` - The extension instance if attached, undefined otherwise.

---
