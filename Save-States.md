# Save States

The Save States section allows you to save the current working state under a custom name and load it again at a later time. Any number of save states can be created.

Manually created save states as well as the automatically generated backup state are stored in the `Data\SaveStates` directory.  
When creating an issue, including the current save state can significantly simplify identifying and reproducing the problem.

## Functions

- Load Last Save  
  - Available only if the "Always create a backup" option is enabled in the [Settings](Settings-Page) section.  
  - Loads the most recent automatically generated backup state, for example after a software crash.

- Load State  
  - Loads a save state that was created manually.  
  - The name of the save state must be provided.

- Save State  
  - Saves the current working state as a new save state.  
  - A name must be provided for the save state.
  - Any existing save state with the specified name will be overwritten.

<img
  alt="Save states overview"
  src="https://github.com/user-attachments/assets/7a456e4b-a255-4141-a0da-6533ad4663de"
  style="max-width: 100%; height: auto;"
/>
