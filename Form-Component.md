# FormComponent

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

Styling
-------

The `FormComponent` includes both inline and external CSS styles. The external styles are defined in the `Form.css` file.

### Inline Styles

Inline styles include:

-   `.MuiFormControl-root`: Adds margin to form controls.
-   `.MuiOutlinedInput-root`: Sets the border radius of outlined inputs.
-   `.MuiButton-contained`: Styles the submit button with a blue background.

### External Styles (Form.css)

External styles include:

-   `.Overlay`: Styles the overlay for the entire form.
-   `.FormContainer`: Positions and styles the form container.
-   `.TitleContainer`: Styles the container for the form title and close button.
-   `.FormTitle`: Styles the form title.
-   `.CloseButton`: Styles the close button.
-   `.FormFieldContainer`: Styles the container for form fields.
-   `.FormField`: Styles an individual form field.
-   `.FormFieldLabel`: Styles the label for form fields.
-   `.FormFieldInput`: Styles the input fields.
-   `.SubmitButton`: Styles the submit button.
-   `.HorizontalLine`: Styles the horizontal line separator.