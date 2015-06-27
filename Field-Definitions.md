The smallest unit of data in Tome is called a _field_. Each field has a name, a textual description, a specific type, a default value for that type, and optional value constraints.

Currently, Tome supports the following basic data types:

* **Boolean.** Boolean value (true or false).
* **Color.** 32-bit RGBA color.
* **Float.** Single-precision floating-point number.
* **Int.** 32-bit signed integer.
* **Reference.** Reference to another record of data (e.g. projectile fired by a weapon).
* **String.** Series of Unicode characters.
* **Vector3F.** Three-dimensional vector of float values.

More data types, such as enums or lists, will be added in future releases.

In _records_, fields are associated with values to make up the actual data of your game.