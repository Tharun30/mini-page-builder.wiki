# Welcome to the mini-page-builder wiki!

## Overview
Mini Page Builder is a web application designed to provide a simple drag-and-drop interface for building and editing page layouts. Users can easily add components, such as labels, input fields, and buttons, to a canvas, adjust their positions, and customize properties. The application allows users to export and import configurations, providing flexibility in managing page layouts.

- [App Component](https://github.com/Tharun30/mini-page-builder/wiki/App-Component)
  - [Page Component](https://github.com/Tharun30/mini-page-builder/wiki/Page-Component)
    - [Form Component](https://github.com/Tharun30/mini-page-builder/wiki/Form-Component)
  - [SideBar Component](https://github.com/Tharun30/mini-page-builder/wiki/SideBar-Component)
    - [Draggable Component](https://github.com/Tharun30/mini-page-builder/wiki/Draggable-Component)

## Overall Architecture:

-   The application is built using React components, organized into several key parts:

-   App: The main container, responsible for rendering the SideBar and Page components.
-   SideBar: Holds draggable elements representing different types of UI components (labels, inputs, buttons).
-   Page: The main content area where users can drop and interact with components.
-   DraggableItem: Individual draggable elements in the SideBar, with labels indicating their types.
-   Form: A modal form used to edit properties of selected components on the Page.

## User Flow:

1.  Dragging and Dropping Components: Users drag components from the SideBar and drop them onto the Page to build their desired layout.
2.  Component Editing: Clicking on a placed component selects it and displays the Form popup.
3.  Form Interaction: Users can edit properties like text, font size, font weight, and position within the Form.
4.  Saving Changes: Clicking the "Save Changes" button in the Form updates the properties of the selected component on the Page.
5.  Additional Features:
    -   Users can import and export page configurations as JSON files.
    -   Local storage saves the dropped components' positions for future sessions.

## Technical Insights:

-   React Hooks: Various hooks like useState and useEffect manage state and side effects throughout the application.
-   Drag and Drop: The application utilizes drag and drop events to move components between the SideBar and the Page.
-   Conditional Rendering: Components like the Form and individual component styles are rendered conditionally based on user interaction and state.
-   Material UI: Icons and buttons leverage Material UI components for visual consistency.