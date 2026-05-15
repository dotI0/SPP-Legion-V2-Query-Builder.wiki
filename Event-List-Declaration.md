# Event, Action, Target, Conditions and Other Declarations

This section is the primary editing area for events. All events are created and edited here.

It provides dedicated tabs for parameters related to events, actions, targets, conditions (not implemented yet), and additional settings such as comments. The panel can be resized to a compact or expanded view using the `>>>` and `<<<` buttons to accommodate different screen sizes.

If a field is left empty, it is automatically set to the default value `0`.  
Changes can be discarded or saved using the controls located below the declaration section.

## Sections

### Event

- Type  
  - The event type ID can be entered directly if known and confirmed by pressing Enter.  
  - Alternatively, the type can be selected using the search dialog.  
  - When editing an existing event with a predefined type, the type can only be changed via the search dialog. Direct input is not available in this case.  
  - A text field below the buttons displays which entry types are compatible with the selected event type.

- Comment  
  - Displays the documentation comment for the selected event type.

- Warning  
  - Displays the documentation warning for the selected event type.

- Values  
  - Contains all fields related to the event itself.
  - ID  
    - The Event ID under which the event is saved.  
    - Automatically assigned by the software based on how the edit section was opened.
  - Event Phase Mask, Event Flags, Link, Event Chance  
    - Fully documented in the TrinityCore documentation.  
    - Used in the same way as in the database.
  - Entry, Source Type, Insert Between  
    - Displayed for informational purposes only.  
    - These values are set automatically by the software.

- Parameters  
  - Provides an input field for each parameter supported by the selected event type.  
  - Parameters not used by the selected type are disabled by default.  
  - Parameter specific comments and warnings are displayed based on the documentation.  
  - Input fields indicate validity using color feedback, green for valid input and red for invalid input.  
  - If predefined values exist for a parameter, they are available through a combo box with descriptive comments.

<img
  alt="Event declaration"
  src="https://github.com/user-attachments/assets/f40be753-95b6-400a-9a1e-15c70d455eed"
  style="max-width: 100%; height: auto;"
/>

### Action

- Type  
  - The action type ID can be entered directly if known or selected using the search dialog.  
  - When editing an existing action, the type can only be changed via the search dialog.  
  - A text field below the buttons indicates which entry types support the selected action type.

- Comment  
  - Displays the documentation comment for the selected action type.

- Warning  
  - Displays the documentation warning for the selected action type.

- Parameters  
  - Provides input fields for all parameters supported by the selected action type.  
  - Unused parameters are disabled by default.  
  - Documentation comments and warnings are shown for each parameter.  
  - Input validation is indicated by color feedback.  
  - Predefined parameter values can be selected from a combo box when available.

<img
  alt="Action declaration"
  src="https://github.com/user-attachments/assets/1deb5ec4-f3de-47a9-990c-647daaa6399d"
  style="max-width: 100%; height: auto;"
/>

### Target

- Type  
  - The target type ID can be entered directly if known or selected using the search dialog.  
  - When editing an existing target, the type can only be changed via the search dialog.  
  - A text field below the buttons displays which entry types are compatible with the selected target type.

- Comment  
  - Displays the documentation comment for the selected target type.

- Warning  
  - Displays the documentation warning for the selected target type.

- Parameters  
  - Provides input fields for all parameters supported by the selected target type.  
  - Unused parameters are disabled by default.  
  - Documentation comments and warnings are shown for each parameter.  
  - Input validation is indicated by color feedback.  
  - Predefined values can be selected using the provided combo box when available.

- Coordinates  
  - Used for target types that require coordinate input.  
  - Values are rounded to five decimal places to match TrinityCore database defaults.  
  - Both comma and dot are supported as decimal separators.

<img
  alt="Target declaration"
  src="https://github.com/user-attachments/assets/f0f5a41e-e926-407c-b01c-8018c00b55da"
  style="max-width: 100%; height: auto;"
/>

### Conditions

This section is not implemented yet.

### Other

- Comment  
  - Allows adding a custom comment to the event.  
  - The comment is appended to the automatically generated comment.

- Auto generated comment  
  - Automatically generated based on the selected event, action, and target types.  
  - Includes the entry name defined in the Entry Selection section.

<img
  alt="Other declaration options"
  src="https://github.com/user-attachments/assets/ea406f4f-3b7d-4943-a3f7-4ac4a9a77cae"
  style="max-width: 100%; height: auto;"
/>
