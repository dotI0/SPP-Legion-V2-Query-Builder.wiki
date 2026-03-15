# Entry Selection

The Entry Selection area is used to define which entries are part of the current scripting project.  
Only selected entries can be used to create and edit events.

Multiple entries can be selected at the same time. All selected entries are grouped together and treated as a single scripting project. When generating SQL queries, all selected entries are taken into account.

## Functions

- Add  
  Adds a new entry to the entry selection.

- Delete  
  Removes the selected entry from the list.  
  All events associated with the selected entry are deleted as well.

- Clear  
  Removes all entries and all associated events at once.

<img
  alt="Entry selection overview"
  src="https://github.com/user-attachments/assets/d89d619d-8562-4f01-af59-2d70a4234cb0"
  style="max-width: 100%; height: auto;"
/>

## Add New Entries

This section is used to add new entries to the entry selection.

- GUID or Entry  
  - Enter either the GUID or the Entry ID.  
  - When using a GUID, the minus sign must be included.  
  - When adding a Timed Action List, the last two digits must be included.

- Entry if GUID  
  - If an entry is added using a GUID, the corresponding Entry ID must be provided here.  
  - This information is required for SQL query generation.  
  - The field can be filled automatically using the "Get Data from ..." buttons.

- Automatic checks  
  - Input valid  
    - Indicates whether the entered data is valid.  
    - Only valid input can be added.
  - Is GUID  
    - Indicates whether the entry is being added using a GUID.

- Type  
  - Select the type of entry to be added.  
  - Event objects may not be implemented in all TrinityCore based cores.  
    - If you are not familiar with event objects, it is recommended not to use this option.  
    - Verify that the required database tables exist before using this type.
  - Smart quests may only be implemented in SPP Legion V2 based cores.  
    - Verify that the required database columns exist before using this type.

- Timed Action List  
  - Enables adding a Timed Action List for the selected entry.  
  - Timed Action Lists are not usable on event objects, area triggers or smart quests.
  - When enabled, the last two digits must be included in the GUID or Entry field.  
    - If you are not familiar with Timed Action Lists, consult the TrinityCore documentation before using this option.

- Name or Alias  
  - This value is used as a readable identifier for the entry throughout the application.  
  - It is used in comments and various tables.  
  - The value can be filled automatically using the "Get Data from ..." buttons.

- Get Data from ... buttons  
  - These buttons require correctly configured database connections in the [Settings](Settings-Page) section.  
  - They can be used to load information such as Entry ID or Name from the selected database.  
  - The GUID or Entry field must contain valid data before using these buttons.  
  - The software checks for existing scripts using the opposite identification method.  
    - If an entry is added using an Entry ID and GUID based scripts exist, the related GUIDs can be added automatically.
    - If an entry is added using a GUID and Entry ID based scripts exist, the related Entry ID and GUIDs can be added automatically.
  - When additional entries are detected, the number of additional entries or GUIDs is displayed.

- Add  
  - Only available when the input is marked as valid.  
  - Adds the entry and all selected additional entries to the entry selection.

<img
  alt="Add new entry"
  src="https://github.com/user-attachments/assets/440f1214-4b4e-4df2-a5fb-b6d41947dc89"
  style="max-width: 100%; height: auto;"
/>
