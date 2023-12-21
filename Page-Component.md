# Page Component

The `Page` component is the main component responsible for rendering the page where users can interact with and customize their page layout. It allows users to drag and drop components, edit their properties, and perform import/export operations.

## State

- **droppedComponents**: An array that holds the components dropped onto the page.
- **showForm**: A boolean indicating whether the form for editing a component is visible.
- **selectedComponentIndex**: Index of the currently selected component.
- **draggedComponent**: Index of the component being dragged.

## Lifecycle Methods

### `useEffect`

1. **Effect on `droppedComponents`:** Saves the `droppedComponents` array to the local storage whenever it changes.

2. **Effect on keyboard events:** Listens for keyboard events, such as Delete and Enter, to trigger actions like deleting a component or opening the form for editing.

## Functions

### `renderElementByType(element)`

This function takes a component object and renders it based on its type (label, input, or button).

### `handleDrop(e)`

Handles the drop event when a draggable component is dropped onto the page.

### `handleDragStart(e, index)`

Sets the index of the dragged component when a drag operation starts.

### `handleDragOver(e)`

Prevents the default drag-over behavior to allow the drop.

### `handleDragEnd()`

Resets the dragged component index after a drag operation ends.

### `handleCloseForm()`

Resets the selected component index and hides the editing form.

### `handleSaveChanges(updatedValues)`

Updates the properties of the selected component with the provided values and closes the form.

### `handleComponentClick(index)`

Sets the selected component index when a component is clicked.

### `handleDeleteComponent(index)`

Deletes the component at the specified index.

### `handleImport()`

Opens a file input dialog for importing a JSON file containing page configuration.

### `handleExport()`

Exports the current page configuration as a JSON file.

## Styling

- **.Page:** Styles the main container for the page, making it a flex container with a vertical column layout.

- **button:** Styles the button elements to have no background or border.

- **.FileDownloadButton, .FileUploadButton:** Styles the export and import buttons.

- **.dropped-components-container:** Styles the container for dropped components, making it a flex container with minimum height and padding.

Feel free to use and modify this documentation as needed. If you have any specific questions or if there's anything else you'd like to include, let me know!
