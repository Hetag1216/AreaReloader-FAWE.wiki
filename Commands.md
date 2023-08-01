### /ar
- Shows plugin's help lines.
***
### /ar help <Command>
- Shows a list of all available commands or the description and proper usage of one when specified.
***
### /ar version
- Shows the current plugin's version and specifics.
***
### /ar create <AreaName> <CopyEntities> <CopyBiomes>
/ar create <AreaName> <CopyEntities> <CopyBiomes>
- Creates a new copy of the selected area.

`CopyEntities`
This will decide whether or not entities inside the selected area should be saved.
If so, whenever the area is loaded, entities saved at the time of creation will be respawned.
**Only true/false values are acceptable!**

`CopyBiomes`
This will decide whether or not the area's biome should be saved.
If so, in case the terrain's biome would be updated, the area would still keep its unique biome saved at the time of creation when being loaded.
**Only true/false values are acceptable!**
***
### /ar load <AreaName>
- Loads an existing area.
***
### /ar delete <AreaName>
- Deletes an existing area.
***
### /ar list 
- Lists all existing areas.
***
### /ar hook
- Shows a help interface for the plugin's hooks and dependencies.
***
### /ar info <AreaName>
- Shows information about a specific existing area.
***
### /ar reload
- Reloads AreaReloader plugin.
***
### /ar display <AreaName>
- Displays the corners of the specified area via particles or blocks.
***
### /ar cancel <AreaName | ALL>
- Stops the area loading for the specified area or all areas.
***
### /ar location <AreaName> <set | teleport>
- Sets a safe location for players to be teleported to when an area loads.
- Teleports yourself to the created safe location for the area.
***