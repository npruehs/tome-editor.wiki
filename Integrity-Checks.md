While working on large-scale projects, it can be hard to keep track all custom fields and references used by all records. Imagine you've defined a custom type, and many fields are using that type. Now, removing that custom type would invalidate all of these fields.

In Tome, you can run _integrity checks_ in order to discover broken references and other issues that might arise while refactoring or cleaning up your project.

## Running Integrity Checks

You can detect current project issues as follows:

1. In the main window, click _Analyze > Run Integrity Checks..._
1. Observe all current project issues in the _Error List_ window.

The error list will show all issues along with their severity, message and location in the project. You can also click on the help link in the Code column to learn more about an issue, why it is reported and how it can be fixed.

![Error List](https://github.com/npruehs/tome-editor/blob/develop/Doc/Manual/Images/ErrorList.png)

There's also a [full list of all issues](https://github.com/npruehs/tome-editor/wiki/Error-Codes) available that can be discovered by Tome.

For convenience, in the user settings, you can turn on automatically running all integrity checks whenever you load or save the project.

Next: [Exporting Data](https://github.com/npruehs/game-data-editor/wiki/Exporting-Data)