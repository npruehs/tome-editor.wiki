As mentioned in the [introduction](https://github.com/npruehs/tome-editor/wiki/Introduction), 
many game engines embrace organizing data as _components_. Usually, a component is nothing more or less than a collection of related fields. For example, you might want to compose a Current Health and a Maximum Health field into a HealthComponent, as neither of them makes much sense without the other. Then, game entities are comprised of multiple components to make up their data.

Clearly, this composition of fields might seem rather arbitrary in some cases, which is why components are optional in Tome. Each field may be part of zero or one component(s).

## Adding Components

Before you can assign fields to components, you need to create some in the Components window.

1. In the main window, click _Fields > Manage Components..._
1. In the Components window, click _Components > New Component..._
1. Enter a name for the new component and click _OK_.

![Components](https://github.com/npruehs/tome-editor/blob/develop/Doc/Manual/Images/Components.png)

## Using Components

After having added one or more components, you can specify their fields in the Field Definitions window.

1. In the main window, click _Fields > Manage Field Definitions..._
1. Double-click any existing field definition, or create a new one.
1. Select the component the field should belong to.

Whenever you edit a record, all fields of the same component are now added or removed at once.

![Record With Components](https://github.com/npruehs/tome-editor/blob/develop/Doc/Manual/Images/RecordWithComponents.png)

> For Tome, components don't have any more impact right now. However, your game engine may need the assignment of fields to components, and thus they are handled by [export templates](https://github.com/npruehs/tome-editor/wiki/Exporting-Data) as well.

## Deleting Components

You can delete existing components as follows:

1. In the main window, click _Fields > Manage Components..._
1. Select the component to delete.
1. Click _Components > Delete Component_.

Next: [Custom Types](https://github.com/npruehs/tome-editor/wiki/Custom-Data-Types)