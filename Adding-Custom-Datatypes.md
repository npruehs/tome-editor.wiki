Tome can be extended to support additional datatypes, such as colors or vectors:

1. In _Fields/fielddefinitionwindow.cpp_, make the new data type available by adding it to the type combo box.
1. In _Fields/fieldtype.h_, add the new type to the _FieldType_ enum.
1. In _Fields/fieldvaluewidget.h_, add a new widget for editing values of the new type.
1. In _Fields/fieldvaluewidget.cpp_, add the new widget and update the functions _getFieldValue_, _setFieldValue_ and _setFieldType_ accordingly.
1. If necessary, add conversion between strings and values of the new type to the _Values/valueconverter_ header and source files.