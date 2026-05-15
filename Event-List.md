# Event List

The Event List displays all events associated with the entries selected in the Entry Selection section.

It provides a detailed overview of all event-related information, including Entry or GUID, Source Type, ID, Link, Event Type, and additional parameters. The structure of the Event List closely matches the layout of the `smart_scripts` database table except for the last column, which shows the amount of linked conditions to the event. 

Events are created and edited using context menu actions, which are described in the [Controls](Event-List-Controls) section.

Events can be opened for editing by double-clicking them in the Event List. Depending on where the double click occurs, the corresponding tab in the Declaration section is opened automatically.

When an event is selected in the Event List, the corresponding entry is automatically selected in the Entry Selection section.

The Event List supports two display modes:

- A compact mode, where all parameters are collapsed into a single column. This mode is intended for smaller displays.
- An expanded mode, where each parameter is displayed in its own column, matching the structure of the database table.

For quick access to additional information, parameter cells can be hovered over to display tooltips containing the relevant documentation for each parameter.

<img alt="image" src="https://github.com/user-attachments/assets/b93c6bb9-79e0-44e6-adf9-78605f20be17" style="max-width: 100%; height: auto;" />

When the "Fit columns to screen" option is enabled, the width of all columns is adjusted to fit the current screen size. Depending on the number of visible columns, this may result in columns becoming too narrow.

Event links are validated automatically and are highlighted using color indicators if they are not valid.

## Event List with Collapsed Parameters

<img
  alt="Event list with collapsed parameters"
  src="https://github.com/user-attachments/assets/4c1f735f-9688-4f19-bd5b-f4f78edf4b3c"
  style="max-width: 100%; height: auto;"
/>

## Event List with Expanded Parameters

<img
  alt="Event list with expanded parameters"
  src="https://github.com/user-attachments/assets/4d69ddf8-7e0c-42ed-bbe2-eb0ad2a49272"
  style="max-width: 100%; height: auto;"
/>
