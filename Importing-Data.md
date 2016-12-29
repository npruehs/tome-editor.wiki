In addition to exporting data, Tome allows you to import data from various sources.

## Creating Import Templates

Just as with exports, Tome needs to know how to import your data. With _import templates_, you tell Tome the type of your data source, the column specifying your record IDs, which records to parent newly imported records to, how table columns relate to your Tome fields, and which table rows to ignore, if any.

    <?xml version="1.0" encoding="UTF-8"?>
    <Template Version="1">
        <Name>Units (CSV)</Name>
        <SourceType>CSV</SourceType>
        <IdColumn>ID</IdColumn>
        <RootRecordId>Unit</RootRecordId>
        <ColumnMap>
            <Mapping ColumnName="Attack Damage" FieldId="AttackDamage"/>
        </ColumnMap>
        <IgnoredIds>
            <Id>COMMENT</Id>
        </IgnoredIds>
        <Parameters/>
    </Template>