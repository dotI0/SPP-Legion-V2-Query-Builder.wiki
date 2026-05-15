# Database Operations

The Database Operations section provides functions for loading existing events from the database for the selected entries and for generating SQL update queries based on the current project state.

## Functions

- Import Events to selected Entry from ...  
  - These buttons require correctly configured database connections in the [Settings](Settings-Page) section.  
  - Imports existing SmartAI events and exiting conditions from a database into the currently selected entry.  
  - See the detailed description below.

- Generate SQL Code  
  - Opens a window that allows the generated SQL update query to be reviewed and copied to the clipboard.  
  - The generated query replaces all existing SmartAI scripts and linked conditions for the selected entries in the database with the events currently defined in the application.  
  - The query also ensures that the required SmartAI-related fields are set correctly in the corresponding `_template` tables.

<img
  alt="Database operations overview"
  src="https://github.com/user-attachments/assets/2b4b7a57-56c2-40e9-b736-24fa940cd789"
  style="max-width: 100%; height: auto;"
/>

## Import Events to Selected Entry from Database

This function allows importing events from the `smart_script` table and linked conditions from the `conditions` table into the currently selected entry.

- Events can be imported from any entry. The entry ID, GUID, and type do not need to match the selected entry.
- All fields except "Name or Alias" must be filled as described in the [Entry Selection](Entry-Selection#add-new-entries) section.

Use the "Use" button to import the events into the selected entry.

You will be prompted to choose whether the imported events should replace the existing events or be added on top of them:

- If you choose to replace the events, all existing events for the selected entry in the query builder will be removed and replaced with the imported events.
- If you choose to add the events, the imported events will be appended to the existing ones. Event IDs will be adjusted automatically to avoid conflicts.

<img
  alt="Import events from database"
  src="https://github.com/user-attachments/assets/6282b632-3f51-4a26-9c10-47dba2979db6"
  style="max-width: 100%; height: auto;"
/>
