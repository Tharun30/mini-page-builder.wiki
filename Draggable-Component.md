# DraggableItem Component

The `DraggableItem` component represents a draggable block in the sidebar. Each block contains an icon for dragging and a label to identify its type.

Features
--------

-   Drag and Drop: Users can drag and drop the `DraggableItem` onto the main page.

# Functions

The `DraggableItem` component consists of functions that handle the drag-and-drop functionality of the draggable block.

## Functions

### `handleDragStart(event: DragEvent)`

This function is called when the drag operation starts. It sets the data to be transferred during the drag and specifies the allowed effects.

- **Parameters:**
  - `event`: A `DragEvent` object representing the drag-and-drop operation.


Props
-----

-   type: Specifies the type of the block. This information is used during the drag-and-drop operation.

-   label: Displays a label to identify the block type.

Styling
-------

The CSS styles define the appearance of the `DraggableItem` component:

-   `cursor: move; cursor: grab;`: Indicates that the component is draggable.
-   `background-color: #ffffff;`: Sets the background color of the block.
-   `width: 100%; height: 3rem;`: Defines the dimensions of the block.
-   `font-size: 16px;`: Sets the font size.
-   `border-radius: 5px;`: Adds rounded corners to the block.
-   `font-family: Open Sans, sans-serif;`: Specifies the font family.
-   `margin-top: 0.5rem;`: Adds top margin to the block.
-   `color: black;`: Sets the text color.
-   `display: flex; justify-content: flex-start; align-items: center;`: Configures the layout of the block.

The `:active` state changes the cursor to "grabbing" when the block is being dragged.

The `DragIndicatorIcon` component is used to represent the dragging icon and is styled as follows:

-   `color: #d4d4d4;`: Sets the color of the dragging icon.
-   `padding: 5px;`: Adds padding to the dragging icon.