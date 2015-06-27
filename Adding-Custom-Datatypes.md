Tome can be extended to support additional datatypes, such as colors or vectors:

1. Add a new member to the [Tome.Model.FieldType](https://github.com/npruehs/tome-editor/blob/master/Source/Tome.Model/Fields/FieldType.cs) enum. 
1. Add the new datatype to the Tome.Model.Data namespace (e.g. [Vector3F](https://github.com/npruehs/tome-editor/blob/master/Source/Tome.Model/Data/Vector3F.cs)).
1. Write a System.ComponentModel.TypeConverter for converting strings to values of the new datatype, and vice versa (e.g. [Vector3FConverter](https://github.com/npruehs/tome-editor/blob/master/Source/Tome.Model/Data/Vector3FConverter.cs)). Apply the TypeConverter attribute to your new datatype class or struct.
1. Specify a reasonable default value for failing conversions in [Tome.Util.ConversionUtils.Convert(object, FieldType)](https://github.com/npruehs/tome-editor/blob/master/Source/Tome/Util/ConversionUtils.cs).
1. Create a new User Control for editing values of the new datatype (e.g. [Vector3FControl](https://github.com/npruehs/tome-editor/blob/master/Source/Tome/Fields/Controls/Vector3FControl.xaml)) (optional).
1. Allow the [Tome.Fields.Controls.ControlFactory](https://github.com/npruehs/tome-editor/blob/master/Source/Tome/Fields/Controls/ControlFactory.cs) to create the proper control for editing values of the new datatype.
