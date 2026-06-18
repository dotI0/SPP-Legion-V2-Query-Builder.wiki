# Condition List

The Condition List displays all conditions currently loaded in the Conditions section.

It provides a detailed overview of all condition-related information, including Source Type, Source Group, Source Entry, Source ID, Else Group, Condition Type, Condition Target, Condition Values, Negative Condition, Error Text ID, Script Name, and Comment. The structure of the Condition List closely matches the layout of the `conditions` database table.

Conditions are created and edited using context menu actions, which are described down below.

Conditions can be opened for editing by double-clicking them in the Condition List. Depending on where the double click occurs, the corresponding tab in the Source, Condition and Comment Declaration section is opened automatically.

For quick access to additional information, parameter cells can be hovered over to display tooltips containing the relevant documentation for each parameter.

<img
  alt="Condition List"
  src="https://github.com/user-attachments/assets/d0af1626-31a0-4a65-afa3-20ef37c71c47"
  style="max-width: 100%; height: auto;"
/>

When a condition is selected in the Condition List, its values can be edited in the Source, Condition and Comment Declaration section.

Unlike the Smart Script Event List, the Condition List does not support expanded parameter columns. All condition fields are always displayed directly in the list, matching the structure of the `conditions` table.

The Condition List supports context menu actions for creating, editing, deleting, and inserting predefined condition sets.

## Condition List Columns

- SourceType
  - Defines where the condition is used.
  - This value corresponds to `SourceTypeOrReferenceId` in the `conditions` table.

- SourceGroup
  - Defines the source group value.
  - The meaning of this field depends on the selected Source Type.

- SourceEntry
  - Defines the source entry value.
  - The meaning of this field depends on the selected Source Type.

- SourceId
  - Defines an additional source identifier.
  - This field is only used by source types that require an additional source ID.

- ElseGroup
  - Defines the else group of the condition.
  - Conditions with different else groups can be used to create alternative condition blocks.

- ConditionType
  - Defines which condition check is used.
  - The condition type ID is displayed together with its documentation name when available.

- ConditionTarget
  - Defines which target the condition is checked against.

- ConditionValue1
  - First parameter of the selected condition type.

- ConditionValue2
  - Second parameter of the selected condition type.

- ConditionValue3
  - Third parameter of the selected condition type.

- NegativeCondition
  - Defines whether the condition result is inverted.
  - `0` means the condition is used normally.
  - `1` means the condition result is negated.

- ErrorTextId
  - Defines the error text used by condition systems that support error messages.

- ScriptName
  - Optional script name value.
  - This field is only used by condition types that require or support a script name.

- Comment
  - Displays an automatically generated description based on the selected source and condition values.

## Context Menu

<img width="180" height="114" alt="image" src="https://github.com/user-attachments/assets/c7d361d9-b470-4345-a78d-1368947273e7" />

The Condition List context menu provides the main editing actions for condition entries.

- New
  - Creates a new condition.
  - The new condition is opened in the Source, Condition and Comment Declaration section.

- New (Same Source)
  - Creates a new condition using the same source values as the selected condition.
  - This is useful when multiple conditions should be attached to the same source.

- Edit
  - Opens the selected condition for editing.
  - The condition values are loaded into the Source, Condition and Comment Declaration section.

- Duplicate
  - Opens a new condition with the values of the selected condition for editing.
  - The condition values are loaded into the Source, Condition and Comment Declaration section.

- Delete
  - Removes the selected condition from the Condition List.

- Insert Cond Set
  - Inserts a predefined condition set.
  - Condition sets are predefined groups of conditions for common use cases.

## Condition Sets

<img width="497" height="47" alt="image" src="https://github.com/user-attachments/assets/7d71a0b5-3f62-495c-9c79-2269590237e0" />

Condition sets are predefined groups of conditions that can be inserted into the Condition List from the context menu.

They are intended for frequently used condition combinations, such as common quest state checks.

Available condition sets may include examples such as:

- Quest > Active, Completed, Not Rewarded
- Quest > Active, Not Completed, Not Rewarded

After selecting a condition set, the related conditions are inserted into the Condition List and can be edited like manually created conditions.

Condition sets are a convenience feature and do not replace manual condition editing. If additional condition sets are required, they can be requested as a feature request through the issue section.