The smallest unit of data in Tome is called a _field_. Each field has a name, a textual description, a specific type, a default value for that type, and optional value constraints.

![Field Definitions](https://github.com/npruehs/tome-editor/blob/develop/Doc/Manual/Images/FieldDefinitions.png)

Currently, Tome supports the following basic data types:

* **Boolean.** Boolean value (true or false).
* **Color.** 32-bit RGBA color.
* **Integer.** 32-bit signed integer.
* **Real.** Single-precision floating-point number.
* **Reference.** Reference to another record of data (e.g. projectile fired by a weapon).
* **String.** Series of Unicode characters.
* **Vector.** Two- or three-dimensional vectors with integer or floating-point numbers.

In [records](https://github.com/npruehs/tome-editor/wiki/Data-Records), fields are associated with values to make up the actual data of your game.

You can also define your own custom [enumerations, lists and maps](https://github.com/npruehs/tome-editor/wiki/Custom-Data-Types).

## Adding Fields

In order to store data for your game, you need to add data fields first.

1. In the main window, click _Fields > Manage Field Definitions..._
1. In the Field Definitions window, click _Fields > New Field..._
1. Enter a name, type, default value and description for the new field.
1. Specify which file to add the new field to.
1. Click _OK_.

An internal unique field identifier will automatically be generated from your field name, but you may change it as you like.

> It is always a good idea to add a precise description of your field. This helps designers to provide the correct data, and reduces the turnaround time when adding new game data. For instance, if you're adding a _Movement Speed_ field, you might want to specify the unit you're using to measure speed (e.g. meters per second, or tiles per turn).

![New Field](https://github.com/npruehs/tome-editor/blob/develop/Doc/Manual/Images/NewField.png)

## Editing Fields

Field definitions can be edited in the Field Definitions window:

1. In the main window, click _Fields > Manage Field Definitions..._
1. In the Field Definitions window, double-click any field.
1. Change name, type, default value and description as desired.
1. Click _OK_.

> Note that changing the type of a field might invalidate the data of any records using that field.

## Deleting Fields

Existing field definitions can be removed in the Field Definitions window as follows:

1. In the main window, click _Fields > Manage Field Definitions..._
1. In the Field Definitions window, select any field.
1. Click Fields > _Delete Field_.

## Field Facets

Tome allows you to put special constraints on fields called _facets_. With field facets, you can specify the minimum value of an integer, the maximum length of a string, or the required parent of a record reference, just to name a few.

Field facets will automatically show up when adding a new field or editing an existing one.

When editing record field values, these facets will be shown in the textual description of the field, and will automatically be enforced by Tome. This allows you to increase data integrity throughout your project.

Next: [Data Records](https://github.com/npruehs/game-data-editor/wiki/Data-Records)