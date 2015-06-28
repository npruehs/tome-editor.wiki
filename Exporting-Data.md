Exporting your data in any arbitrary format is what makes Tome really useful compared to similar tools. No matter what game engine you use, or which data format you prefer, you can automatically write and format your data in any way you like.

## Crating Export Templates

Tome needs to know how to export your data. You specify your custom output format by creating five template files that will be automatically injected and filled where appropriate by Tome. Special placeholder strings will be filled with our actual data.

The following sections will describe each of the five template files in detail.

### Export File Template (.texportf)

For each record data file in your project (.tdata), Tome will create a data file of your custom output format. It will write your file template, and replace the special placeholder string `$RECORDS$` with the actual record data (see below).

An example JSON export file template might look like this:

    {
      "records": [
    $RECORDS$
      ]
    }


### Export Record Template (.texportr)

Upon encountering the `$RECORDS$` placeholder in the file template (see above), Tome will inject all of your records by applying your record template. You may use `$RECORD_ID$` and `$RECORD_FIELDS$` placeholders to specify where to insert your actual data:

        {
          "id": "$RECORD_ID$",
    $RECORD_FIELDS$
        }

### Export Field Value Template (.texportv)

Finally, Tome will write the actual values of all of your record fields by applying your field value template. Two placeholders `$FIELD_ID$` and `$FIELD_VALUE$` will be automatically replaced:

          "$FIELD_ID$": "$FIELD_VALUE$"

