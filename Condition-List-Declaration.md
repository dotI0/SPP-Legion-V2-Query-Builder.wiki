# Condition List Declaration

The Condition List Declaration section is used to create and edit entries for the Condition List.

It is located on the right side of the Conditions section and contains the editable values for the currently selected condition. The declaration area is divided into three tabs:

- Source
- Condition
- Other

Each tab represents a specific part of a condition entry. The values entered here are later displayed in the Condition List and used when generating SQL code for the `conditions` table.

Conditions can be edited by selecting `Edit` from the Condition List context menu or by double-clicking a row in the Condition List.

Depending on which column is double-clicked, the matching declaration tab is opened automatically.

If a field is left empty, the default value `0` is used.

Changes can be discarded or saved using the controls below the declaration section or by using the corresponding keyboard shortcuts.

Save: Shift+Enter
Discard: Shift+Escape

## Source

<img width="897" height="616" alt="image" src="https://github.com/user-attachments/assets/bd62480c-d946-463a-92c5-248404101c2a" />

The Source tab defines where the condition is used.

The selected Source Type determines how SourceGroup, SourceEntry, SourceId, and ConditionTarget are interpreted.

### Source Type

Defines the condition source type.

The source type ID can be entered manually if known. Pressing `Accept` confirms the entered value.

The `Search / Change` button opens the source type search window. This can be used to search for and select a source type instead of entering the numeric ID manually.

After selecting a source type, the related documentation is displayed in the Comment and Warning fields.

### Comment

Displays the documentation comment for the selected Source Type.

This field explains how the selected source type is used and what kind of data it expects.

### Warning

Displays additional warnings for the selected Source Type.

Warnings may contain important usage notes, limitations, or special requirements.

### SourceGroup

Defines the SourceGroup value of the condition.

The meaning of this field depends on the selected Source Type.

For example, for `CONDITION_SOURCE_TYPE_CREATURE_LOOT_TEMPLATE`, this field can represent the CreatureID or a reference loot template ID.

The field-specific Comment and Warning boxes below the input display additional documentation for the selected source type.

### SourceEntry

Defines the SourceEntry value of the condition.

The meaning of this field depends on the selected Source Type.

For example, for `CONDITION_SOURCE_TYPE_CREATURE_LOOT_TEMPLATE`, this field can represent the item ID inside the creature or reference loot template.

The field-specific Comment and Warning boxes below the input display additional documentation for the selected source type.

### SourceId

Defines the SourceId value of the condition.

This field is only used by source types that require an additional source identifier.

If the selected source type does not use SourceId, the field is disabled.

### ConditionTarget

Defines the ConditionTarget value of the condition.

This field is only used by source types that require or support a condition target.

If the selected source type does not use ConditionTarget, the field is disabled.

### Values and Dropdowns

Value fields can be entered manually.

If predefined values are available, they can be selected from the dropdown next to the input field.

The input fields use validation feedback. Valid values are shown in green, invalid values are shown in red.

## Condition

<img width="900" height="621" alt="image" src="https://github.com/user-attachments/assets/d66b64ee-5f94-4125-80cf-fec70d7a4f04" />

The Condition tab defines the actual condition check.

The selected Condition Type determines which condition values are used and how they are interpreted.

### Condition Type

Defines the condition type.

The condition type ID can be entered manually if known. Pressing `Accept` confirms the entered value.

The `Search / Change` button opens the condition type search window. This can be used to search for and select a condition type instead of entering the numeric ID manually.

After selecting a condition type, the related documentation is displayed in the Comment and Warning fields.

### Comment

Displays the documentation comment for the selected Condition Type.

This field explains what the selected condition checks.

### Warning

Displays additional warnings for the selected Condition Type.

Warnings may contain important usage notes, limitations, or special requirements.

### ConditionValue1

Defines the first parameter of the selected Condition Type.

The meaning of this field depends on the selected condition type.

For example, for `CONDITION_ITEM_EQUIPPED`, this field represents the item ID.

The field-specific Comment and Warning boxes below the input display additional documentation for the selected condition type.

### ConditionValue2

Defines the second parameter of the selected Condition Type.

This field is only enabled if the selected condition type uses a second parameter.

If the selected condition type does not use ConditionValue2, the field is disabled.

### ConditionValue3

Defines the third parameter of the selected Condition Type.

This field is only enabled if the selected condition type uses a third parameter.

If the selected condition type does not use ConditionValue3, the field is disabled.

### ElseGroup

Defines the ElseGroup value of the condition.

ElseGroup is used to group conditions into alternative condition blocks.

If no alternative condition grouping is required, this value should remain `0`.

### ScriptName

Defines the ScriptName value of the condition.

This field is only required for condition types that use a script name.

If the selected condition type does not require a script name, the field should remain empty.

### Negative Condition

Defines whether the result of the condition is inverted.

If this option is disabled, the condition must be true.

If this option is enabled, the condition must be false.

## Other

<img width="903" height="623" alt="image" src="https://github.com/user-attachments/assets/58e536d8-c8b7-4f5b-9e4b-1e211caf1761" />

The Other tab contains comment-related values for the condition.

### Comment

Allows adding a custom comment to the condition.

This comment can be used to describe the purpose of the condition manually.

### Auto Generated Comment

Displays the automatically generated comment for the condition.

The generated comment is based on the selected Source Type and Condition Type.

For example:

```text
CREATURE_LOOT_TEMPLATE > ITEM_EQUIPPED