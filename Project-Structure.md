## Tome Files

Common Tome projects consist of several files, each of which can be checked in to version control for easy collaboration.

* **Project File (.tproj) ([Example](https://github.com/npruehs/tome-editor/blob/develop/Doc/Examples/Tome%20Example%20Data%20Project/Tome%20Example%20Data%20Project.tproj) &middot; [Schema](https://github.com/npruehs/tome-editor/blob/develop/Source/Tome/Features/Projects/Model/TomeProject6.xsd)).** Contains base data about the project such as its name. Also holds references to all files of the other types mentioned below.
* **Field Definition Files (.tfields) ([Example](https://github.com/npruehs/tome-editor/blob/develop/Doc/Examples/Tome%20Example%20Data%20Project/Tome%20Example%20Data%20Project.tfields) &middot; [Schema](https://github.com/npruehs/tome-editor/blob/develop/Source/Tome/Features/Fields/Model/TomeFields.xsd)).** Specify names and types, textual descriptions and default values for all available data fields of the game.
* **Data Files (.tdata) ([Example](https://github.com/npruehs/tome-editor/blob/develop/Doc/Examples/Tome%20Example%20Data%20Project/Tome%20Example%20Data%20Project.tdata)).** Hold the main game data, collections of records with field values.
* **Component Files (.tcomp) ([Example](https://github.com/npruehs/tome-editor/blob/develop/Doc/Examples/Tome%20Example%20Data%20Project/Tome%20Example%20Data%20Project.tcomp) &middot; [Schema](https://github.com/npruehs/tome-editor/blob/develop/Source/Tome/Features/Components/Model/TomeComponents.xsd)).** Combine multiple fields into components.
* **Custom Type Files (.ttypes) ([Example](https://github.com/npruehs/tome-editor/blob/develop/Doc/Examples/Tome%20Example%20Data%20Project/Tome%20Example%20Data%20Project.ttypes) &middot; [Schema](https://github.com/npruehs/tome-editor/blob/develop/Source/Tome/Features/Types/Model/TomeTypes2.xsd)).** Store custom types, such as user-defined enumerations and their constraints.
* **Export Template Files (.texport) ([Example](https://github.com/npruehs/tome-editor/blob/develop/Doc/Examples/Tome%20Example%20Data%20Project/Data%20Export%20JSON.texport) &middot; [Schema](https://github.com/npruehs/tome-editor/blob/develop/Source/Tome/Features/Export/Model/TomeExportTemplate2.xsd)).** Specify how to export game data so it can be read by the game engine.

Tome has three different ways of assigning unique ids to data records.

* **Integer.** Automatically assign increasing positive integer ids to all records.
* **UUID.** Automatically assign Universally Unique Identifiers (UUIDs) to all records.
* **String.** Manually assign string ids to all records.

When choosing integer ids or UUIDs, Tome will automatically assign a new id whenever you create a new data record, or duplicate an existing one. You can always check the record ids, but won't be able to change them.

You can also manually assign string ids to your data records. In this case, you always have to specify an id yourself when creating a new record, or duplicating an existing one. If you try to assign the same string id twice, Tome will show an error message. You can always check and change the record ids.


## Creating Projects

Creating a new Tome project is pretty straight-forward:

1. Click _File > New Project..._
1. Specify a project name and location to create the project files at.
1. Decide which type of record ids you want to use for your project.
1. Click _OK_.

When creating a new Tome project, the above files will be created automatically in the specified directory.

![New Project](https://github.com/npruehs/tome-editor/blob/develop/Doc/Manual/Images/NewProject.png)

## Opening Projects

Opening an existing Tome project is as easy as creating a new one:

1. Click _File > Open Project..._
1. Navigate to the location of the project to open and select the .tproj file.
1. Click _Open_.

This will load the specified project, along with all of its field definitions and records.

## Saving Projects

The current Tome project can be saved as follows:

1. Click _File > Save Project._

When saving the current project, all changes to field definitions and records will be written to disk.

## Adding/Removing Project Data Files

You can add new or existing files to, or remove existing files from your project as follows:

1. In the main window, click _Project > Project Overview..._.
1. Select the tab representing the type of the file you want to add or remove (e.g. _Records_).

Then, you may

* Click _Add New..._ to create a new data file and add it to your project.
* Click _Add Existing..._ to add an existing data file to your project.
* Click _Remove_ to remove the selected data file from your project. The file won't be deleted on disk.
* Click _Navigate To..._ to open the folder containing the selected file in your Explorer or Finder.

![Project Overview](https://github.com/npruehs/tome-editor/blob/develop/Doc/Manual/Images/ProjectOverview.png)

Next: [Field Definitions](https://github.com/npruehs/game-data-editor/wiki/Field-Definitions)