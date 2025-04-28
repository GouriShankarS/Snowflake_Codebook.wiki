Welcome to the Snowflake_Codebook wiki!
Combined_Metadata = 
UNION(
    SELECTCOLUMNS(
        INFO.VIEW.MEASURES(),
        "Type", "Measure",
        "TableName", [TABLE_NAME],
        "FieldName", [MEASURE_NAME]
    ),
    SELECTCOLUMNS(
        INFO.VIEW.COLUMNS(),
        "Type", "Column",
        "TableName", [TABLE_NAME],
        "FieldName", [COLUMN_NAME]
    ),
    SELECTCOLUMNS(
        INFO.VIEW.TABLES(),
        "Type", "Table",
        "TableName", [TABLE_NAME],
        "FieldName", BLANK()
    )
)

Combined_Metadata = 
UNION(
    SELECTCOLUMNS(
        INFO.VIEW.MEASURES(),
        "Type", "Measure",
        "TableName", [TABLE_NAME],
        "FieldName", [MEASURE_NAME]
    ),
    SELECTCOLUMNS(
        INFO.VIEW.COLUMNS(),
        "Type", "Column",
        "TableName", [TABLE_NAME],
        "FieldName", [COLUMN_NAME]
    ),
    SELECTCOLUMNS(
        INFO.VIEW.TABLES(),
        "Type", "Table",
        "TableName", [TABLE_NAME],
        "FieldName", BLANK()
    )
)

