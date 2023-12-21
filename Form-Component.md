The `FormComponent` is responsible for rendering a form that allows users to edit the properties of a selected component on the page.

## Props

- **initialValues**: An object containing the initial values of the component being edited.
- **onCloseForm**: A callback function triggered when the user closes the form.
- **onSaveChanges**: A callback function triggered when the user saves changes made in the form.

## Functions

### `handleChange(field: string, value: string)`

This function updates the form state when a user changes the value of a form field.

- **Parameters:**
  - `field`: The name of the form field being changed.
  - `value`: The new value of the form field.

### `handleSaveChanges()`

This function is called when the user clicks the "Save Changes" button. It invokes the `onSaveChanges` callback with the updated form state.
