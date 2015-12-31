Tome can be extended to support additional datatypes, such as colors or vectors:

1. In Fields/fielddefinitionwindow.cpp, make the new data type available by adding it to the type combo box.
1. In Fields/fieldtype.h, add the new type to the FieldType enum.
1. In Fields/fieldvaluewidget.h, add a new widget for editing values of the new type.
1. In Fields/fieldvaluewidget.cpp, add the new widget and update the functions getFieldValue, setFieldValue and setFieldType accordingly.
1. If necessary, add conversion between strings and values of the new type to the Values/valueconverter header and source files.