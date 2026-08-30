JsonForm provides several custom events that you can listen for to handle interactions with the form.

## `json-form.init`

- **Description**: Triggered when a JsonForm instance is initialized.
- **Use Case**: Run code when a JsonForm instance is created and ready to use.

## `json-form.append`

- **Description**: Triggered when an input element is appended to the form.
- **Use Case**: React when new input elements are added to the form.

## `json-form.updating`

- **Description**: Fired when the form begins updating.
- **Use Case**: Prepare for form updates, such as displaying loading indicators or disabling form interactions.

## `json-form.updated`

- **Description**: Fired when the form has been successfully updated.
- **Use Case**: Run code after the form has been updated, such as refreshing related UI elements.

## `json-form.update.target`

- **Description**: Triggered when the form's target element is updated.
- **Use Case**: Respond to changes in the form's target element.

## `json-form.change`

- **Description**: Fired when the value of an input element changes due to events like 'focus,' 'blur,' 'mousedown,' 'keydown,' or 'keyup.'
- **Use Case**: Track and react to input value changes, such as validating input or updating related UI elements.

## `json-form.clear`

- **Description**: Triggered when the form is cleared, resetting it to its initial state.
- **Use Case**: Reset related UI elements or data when the form is cleared.
