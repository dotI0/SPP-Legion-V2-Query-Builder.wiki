# Controls

This page describes the available controls and context menu actions of the Event List section.

## Functions

### Create a New Event

<img
  alt="Create new event context menu"
  src="https://github.com/user-attachments/assets/c1c09176-efdb-4f4e-bb54-038dfb36b488"
  style="max-width: 100%; height: auto;"
/>

- Create New (for selected entry)  
  - Creates a new event for the currently selected entry in the Entry Selection.  
  - The Event ID is set to the next available ID for the entry.

- Create New Above (for selected entry)  
  - Creates a new event for the selected entry.  
  - The Event ID is set to the ID of the currently selected event.  
  - The selected event and all following events are shifted down by one ID to make room for the new event.

- Create New Below (for selected entry)  
  - Creates a new event for the selected entry.  
  - The Event ID is set to one ID higher than the selected event.  
  - All following events are shifted accordingly.

- Create New (for specific entry)  
  - Opens a list of all entries currently present in the Entry Selection.  
  - Selecting an entry creates a new event with the next available ID for that entry.

---

### Move an Existing Event

<img
  alt="Move event context menu"
  src="https://github.com/user-attachments/assets/3e99ea24-1a1c-479f-817f-bea72a27f3d1"
  style="max-width: 100%; height: auto;"
/>

- One ID Down  
  - Moves the selected event one ID down.  
  - The event is swapped with the event below it, which is visually above due to ID ordering.  
  - If the event already has ID 0, no action is performed.

- One ID Up  
  - Moves the selected event one ID up.  
  - The event is swapped with the event above it, which is visually below due to ID ordering.  
  - If no event exists above, a new ID is assigned.

- Close Gaps  
  - Removes gaps in the event ID sequence for the selected entry.  
  - For example, IDs `1, 2, 4, 5, 8` will be reordered to `1, 2, 3, 4, 5`.

---

### Edit Row

- Loads the selected event into the Declaration section.  
- When saved, the existing event row is overwritten.

---

### Duplicate an Existing Event

- Loads the selected event into the Declaration section.  
- When saved, the event is duplicated and added as a new row.

---

### Delete a Single Event

- Deletes the selected event and closes the resulting ID gap automatically.  
- Any links referencing the deleted event are replaced with an invalid placeholder value.

---

### Clear All Events of the Selected Entry

- Deletes all events associated with the currently selected entry in the Entry Selection.
