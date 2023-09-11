The JsonForm library provides several custom events that you can listen for to handle various interactions with the form. Below are the available events:

## `json-form.init`

- **Description**: Triggered when a JsonForm instance is initialized.
- **Use Case**: You can use this event to perform actions when a JsonForm instance is created and ready for use.

## `json-form.append`

- **Description**: Triggered when an input element is appended to the form.
- **Use Case**: This event allows you to react to the addition of new input elements to the form.

## `json-form.updating`

- **Description**: Fired when the form begins updating.
- **Use Case**: Use this event to prepare for form updates, such as displaying loading indicators or disabling form interactions during an update.

## `json-form.updated`

- **Description**: Fired when the form has been successfully updated.
- **Use Case**: You can use this event to perform actions after the form has been updated, such as updating UI elements or handling post-update logic.

## `json-form.update.target`

- **Description**: Triggered when the form's target element is updated.
- **Use Case**: This event allows you to respond to changes in the form's target element, which may occur during form updates.

## `json-form.change`

- **Description**: Fired when the value of an input element changes due to events like 'focus,' 'blur,' 'mousedown,' 'keydown,' or 'keyup.'
- **Use Case**: You can use this event to track and react to changes in input values, such as validating input or updating related UI elements.

## `json-form.clear`

- **Description**: Triggered when the form is cleared, resetting it to its initial state.
- **Use Case**: Use this event to perform actions when the form is cleared, such as resetting UI elements or data.