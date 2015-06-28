Programmers are lazy. So are we. While you could add all of your field definitions through the [Field Definitions window](https://github.com/npruehs/tome-editor/wiki/Field-Definitions), Tome allows you to automatically import fields from the source code of your game. This is achieved through comment parsing, similar to the approach used by API documentation generation tools such as [Doxygen](http://www.stack.nl/~dimitri/doxygen/) or [Sandcastle](https://sandcastle.codeplex.com/).

## Tome Comment Format

When parsing source code files, Tome looks for specific tags that indicate relevant fields. Currently, the following tags are supported:

* `@tomeid` - Field id.
* `@tomedn` - Field display name.
* `@tometype` - Field type.
* `@tomedesc` - Field description.
* `@tomedefault` - Field default value.

It doesn't matter where these tags appear or which comment style you use, or in which order these tags are found. When parsing source code files, Tome basically does the following:

For each source code file, for each line:

1. If the line contains `@tomeid`, begin a new field definition.
1. If the line contains any other of the above tags, change the respective value of the current field definition.

For example, your source code might contain the following field (C#):

	/// <summary>
	///   Maximum health of this entity. If reduced to zero, it dies.
	/// </summary>
	/*
	   @tomeid Health
	   @tomedn Health
	   @tometype Int
	   @tomedesc Maximum health of this entity. If reduced to zero, it dies.
	   @tomedefault 100
	 */
	public int Health { get; set; }

## Importing Field Definitions

If your source code contains any of the above tags, you can easily import field definitions as follows:

1. In the main window, click _Import > Import Field Definitions..._
1. Navigate to the root of your game project.
1. Click _OK_.

Tome will automatically parse all source code files in the specified folder and its subfolders, adding new fields and updating existing ones as necessary.

## Supported Languages

Currently, Tome checks files with the following extensions:

* `.c`
* `.cpp`
* `.cs`
* `.java`
* `.php`
* `.py`

If you need any additional file extensions, [feel free to tell us](https://github.com/npruehs/tome-editor/issues/new)!