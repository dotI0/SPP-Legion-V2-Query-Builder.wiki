# Settings

The Settings section allows configuration of database connections and various application related options.

## General

- Always create a backup  
  - When enabled, the software creates a save file named `LastState` after every change.  
  - This file serves as an emergency backup and convenience feature.  
  - The backup can be loaded manually using a button in the main window or automatically on application startup.

- Try to load LastState on startup  
  - When enabled, the software attempts to load the `LastState` save file during startup, if it exists and can be loaded successfully.

## Visuals

- Dark Mode (experimental)  
  - Switches the application theme to a dark appearance.  
  - This feature is experimental. Longer loading times and visual glitches may occur.

- Remember window position  
  - The application will start at the same screen position where it was closed previously.  
  - Safeguards are implemented to prevent the window from opening in an unreachable area, for example if a monitor has been disconnected since the last start.

- Show small Event Edit section on startup  
  - The "Event, Action and Target Declaration" section will start in its collapsed state.  
  - This is equivalent to manually using the `>>>` button.

- Skip logo on startup  
  - The logo animation will not be shown when the application starts.  
  - The animation can also be skipped manually by clicking on it.

## Databases

The software supports multiple database connections. Each database configuration follows the same structure.

### DB1, DB2 and DB3

- Enabled  
  - Enables or disables all application functionality related to this database connection.

- creature_template_wdb existing  
  - Must be enabled if the database contains the `creature_template_wdb` table.  
  - This option affects how SQL queries are generated and handled by the software.

- Server, Port, User, Password  
  - Connection information required to access the database.

- Alias  
  - A custom name used to label buttons and references related to this database within the application.

- World DB name  
  - The full name of the world database, for example `mop_world`, `legion_world`, or `world`.

<img
  alt="Settings overview"
  src="https://github.com/user-attachments/assets/1271a89b-4b7e-49d5-8660-acc4ee512cf1"
  style="max-width: 100%; height: auto;"
/>
