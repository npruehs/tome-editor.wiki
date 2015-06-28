Programmers are lazy. So are we. While you could add all of your field definitions through the Field Definitions window, Tome allows you to automatically import fields from the source code of your game. This is achieved through comment parsing, similar to the approach used by API documentation generation tools such as Doxygen or Sandcastle.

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
