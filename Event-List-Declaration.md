# Event, Action, Target, Conditions and Other Declarations

This section is the primary editing area for events. All events are created and edited here.

It provides dedicated tabs for parameters related to events, actions, targets, conditions, and additional settings such as comments. The panel can be resized to a compact or expanded view using the `>>>` and `<<<` buttons to accommodate different screen sizes.

If a field is left empty, it is automatically set to the default value `0`.  
Changes can be discarded or saved using the controls below the declaration section or by using the corresponding keyboard shortcuts.

Save: Shift+Enter
Discard: Shift+Escape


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

The condition list displays all conditions currently assigned to the selected Smart Script event.

- Add
  - Opens the Set Condition Type window.
  - The configured condition is added to the condition list after pressing Set.

- Delete
  - Removes the selected condition from the condition list.
  - Only the selected condition row is deleted.

- Double-Click Entry
  - Opens the selected condition for editing

<img
  alt="Linked Condition Table"
  src="https://github.com/user-attachments/assets/621c7a9c-0fa4-4ca6-860d-3f65b51da8a5"
  style="max-width: 100%; height: auto;"
/>

The Set Condition Type window is used to create or edit a single condition for the currently selected Smart Script event.

After pressing Set, the configured condition is added to the condition list of the Smart Script Conditions tab.

#### Condition Type

The Condition Type section defines which condition check should be used.

- Condition Type
  - The condition type ID can be entered manually if known.
  - Pressing Accept confirms the entered value.

- Search / Change
  - Opens the condition type search dialog.
  - This can be used to search for a condition type instead of entering the numeric ID manually.

- Comment
  - Displays the documentation comment for the selected condition type.

- Warning
  - Displays additional warnings for the selected condition type.

#### Condition Values

The ConditionValue fields define the parameters used by the selected condition type.

Depending on the selected condition type, some fields may be enabled or disabled automatically.

#### Additional

The Additional section contains values that are not direct condition parameters but are still part of the condition entry.

ElseGroup:

Defines the else group of the condition.
Conditions with the same ElseGroup are evaluated together. Different ElseGroups can be used to create alternative valid condition sets.
If no special else grouping is required, this value should remain `0`.

ConditionTarget:

Defines which object the condition should be checked against.

- Invoker
  - Uses the invoker as the condition target.
  - This is the default target for many SmartAI-related conditions.

- Object
  - Uses the object as the condition target.
  - This is only useful for conditions where the object target is valid.

ScriptName:

Optional script name value.

Negative Condition:

Inverts the result of the condition.


#### Buttons

- Cancel
  - Closes the window without applying changes.

- Set
  - Applies the configured condition.
  - The condition is added to the condition list or updates the currently edited condition, depending on how the window was opened.

#### Input Validation

Input fields may use color feedback to indicate whether the current value is valid.

If a value field is left empty and the condition supports a default value, the value `0` is used.

<img
  alt="Condition Type Selection"
  src="https://github.com/user-attachments/assets/b74a087d-906d-49a9-9b61-7a55a06bfb99"
  style="max-width: 100%; height: auto;"
/>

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
