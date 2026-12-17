.. _testdata_converter:

Test Data Conversion Tool
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
The Test Data Conversion Tool converts test data of the testing framework between Excel format and YAML format in both directions. Existing test data written in Excel format can be moved to YAML format, which is easy for AI agents to handle.

To have the testing framework read the converted test data in YAML format, follow the steps in :ref:`Change the test data format to YAML <testdata_setting-yaml>` in :ref:`Test Data Settings (Format, Location, and Omitted Values) <testdata_setting>`.

This tool treats neither Excel format nor YAML format as the authoritative one. Instead, it places an intermediate model between them that holds only the meaning defined by the testing framework specification. Excel format and YAML format are treated as representations of that meaning in their respective notations. Conversion is performed by reading the source format into the intermediate model and writing the intermediate model out to the target format.

Either Excel format or YAML format can be specified as the source and the target. If the same format is specified for the source and the target, the tool reads the data into the intermediate model and writes it back to the same format. This can be used to check whether existing test data can be represented correctly in the intermediate model. In this case, specify a directory different from the input directory as the output directory. Since the conversion removes information that the testing framework does not read, such as comments (see :ref:`Round-tripping without changing the meaning <testdata_converter-round_trip>`), overwriting the input files in place cannot be undone. If a file to be output is the input file itself, the conversion is aborted regardless of the overwrite setting.

.. image:: images/testdata_converter/converter_components.png
  :scale: 100

.. tip::

  All values written to YAML format, except null values, are enclosed in double quotes. According to the YAML specification, an unquoted ``123`` is interpreted as a number, and leading and trailing spaces are dropped. To keep numbers and spaces as strings, they must be quoted. Only a null value is represented by an unquoted ``null`` to distinguish it from the string ``"null"``. When reading, the YAML library removes the enclosing double quotes, so they do not remain in the value.

  For the same reason, keys whose names are decided by the creator of the test data, such as column names and directive names, are also enclosed in double quotes. This is because unquoted keys such as ``null``, ``true``, and ``1`` are interpreted as null, a boolean, and a number instead of strings. Keys defined by the notation, such as ``table`` and ``rows``, are not quoted.

.. _testdata_converter-round_trip:

Round-tripping without changing the meaning
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When data makes a round trip from a format through the intermediate model back to the same format, its meaning in the testing framework specification does not change. Since the intermediate model is common to both formats, the meaning in the specification does not change even when data is converted from Excel format to YAML format and back to Excel format. The information that the intermediate model holds and does not hold is as follows.

.. list-table::
  :class: white-space-normal
  :widths: 25,75
  :header-rows: 1

  * - Category
    - Handling in the intermediate model
  * - Structure
    - Held in the parsed state. The model has the boundaries of record layouts, the role of each row, and the correspondence between field names and values
  * - Values
    - Held unconverted. Special notations such as ``${systemTime}`` are not resolved and are held as strings
  * - Intentionally specified information
    - Held without loss. Record types left blank fall under this category
  * - Meaningless information
    - Not held. Comments, marker columns, and blank rows outside data blocks are removed

What is not reproduced in a round trip
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This tool preserves the meaning in the testing framework specification regardless of the formats it converts between (see :ref:`Round-tripping without changing the meaning <testdata_converter-round_trip>`). Even if the representation in each format changes, the content of the tests does not change. On that basis, this section lists what is not reproduced in a round trip and the rules specific to this tool. The only information that is not reproduced is information that the testing framework does not read.

**Not reproduced**. None of these are read by the testing framework.

* Cell colors, formatting, and merged cells in Excel format, and comments in YAML format. Formatting when writing to Excel format is newly applied according to the settings in :ref:`Format the Excel format output <testdata_converter-xls_format>`. If not set, the default values are applied
* Values of marker columns. Only the values are lost; the entries themselves remain (see :ref:`Handle comments, marker columns, and empty entries <testdata_notation-comment_and_marker>`). As an exception, a data block whose column name row consists only of marker columns is converted with the marker columns and their values preserved, because the number and order of entries are meaningful (:ref:`Example <testdata_examples-comment_and_marker>`)
* Empty cells at the end of the column name row of tables and ``LIST_MAP``. The testing framework itself removes them when reading from Excel format
* The order of sheets and data blocks. Sheets are reordered by sheet name (file name in YAML format). When writing to Excel format, tables, files, and messages for sending synchronous message that have group IDs are written together for each combination of data type and group ID. This is because, in Excel format, if another data block is placed between data blocks of the same group, the later data block is not read as part of the group. Since the testing framework retrieves data by sheet name and identifier, the data read does not change even if the order changes. However, when messages for sending synchronous message in YAML format are read only by the identifier value, the entries read may differ before and after conversion (see the YAML format case in :ref:`Selecting data by group ID <testdata_notation-group_id>`)

**Preserved as is** (items that are easily misunderstood as being lost)

* Special notations specific to the testing framework (``${systemTime}``, ``${binaryFile:...}``, and so on). This tool does not interpret them and writes them to the target format in their original notation. These notations are interpreted by the testing framework when the tests are run (:ref:`Example <testdata_examples-special_notation>`)
* Empty cells in data rows. The notation defines their meaning (such as skipping an entry whose elements are all empty; see :ref:`How to Write Test Data <testdata_notation>`), and this tool converts them while preserving that meaning (:ref:`Example <testdata_examples-comment_and_marker>`)

**Rules specific to this tool**

* When writing table data that has no column names to Excel format, the name of the marker column placed in the column name row is ``[EMPTY]``. Placing a marker column itself is defined by the test data notation (see :ref:`Write table data <testdata_notation-table_data>`), and the name is the rule of this tool (:ref:`Example <testdata_examples-empty_table>`)
* For data types whose collection method is "group" (tables, files, and messages for sending synchronous message), in a sheet where another data block is placed between data blocks with the same data type and the same group ID, the testing framework stops collecting partway in Excel format and does not read the later data blocks as part of the group (see :ref:`Selecting data by group ID <testdata_notation-group_id>`). Since YAML format has no notation equivalent to this interruption, this tool continues the conversion without outputting the data blocks that were not read, and issues a warning. Only the data blocks that the testing framework did not read are not output (:ref:`Example <testdata_examples-group_id>` of group IDs)

  However, messages for sending synchronous message may also be read only by the identifier value regardless of the group ID, as when they are read by the mockup class of the subfunction unit test. With this way of reading, a later data block separated by another data block is still read if it is the first data block in the sheet with that data type and identifier. Therefore, of the data blocks that were not read, this tool outputs those to which this applies at their original positions, with the group ID removed (or as is for messages without a group ID). Warnings are issued separately for the data blocks that are not output and the data blocks that are output at their original positions
* If a group ID is written in the identifier row of ``LIST_MAP`` in Excel format, the data is converted with the group ID removed, and a warning is issued. This is because the testing framework retrieves ``LIST_MAP`` only by the identifier and does not use the group ID. ``list_maps`` in YAML format has no item for writing a group ID
* If a single sheet in Excel format contains multiple ``LIST_MAP`` or ``MESSAGE`` blocks with the same identifier, only the first data block is converted, as in the testing framework, and the second and subsequent ones are not output. For ``LIST_MAP``, a warning is issued that they are not output. For ``MESSAGE``, no warning is issued
* If the column name row of a table or ``LIST_MAP`` in Excel format contains multiple columns with the same name, the value of the rightmost column is used, a warning is issued, and the conversion continues. The testing framework also uses the value of the rightmost column when reading from Excel format, so the result is the same. The warning includes the file name, sheet name, identifier of the data block, and the duplicated column name. If the duplication is unintended, check the column name row of the source
* If the first row that determines the column names of a table or ``LIST_MAP`` in YAML format contains multiple column names that differ only in case (for example, ``id`` and ``ID``), the value of the column written later is used, a warning is issued, and the conversion continues. Since the testing framework reads column names converted to uppercase, column names that differ only in case become the same column. As in Excel format, the value of the rightmost column (the column written later) is used, so the result is the same. The warning includes the file path, section, group ID, and the duplicated column name. If the duplication is unintended, check the column names of the source
* For directives of files and messages, only the directives written in the data block, plus ``file-type``, are output. :ref:`Default values of directives <testdata_setting-directive_defaults>` and the values that the testing framework supplies by default (such as ``,`` for ``field-separator`` of variable-length files) are not output. If they were output, the default values at the time of conversion would be written into the data block, and changes to the default value settings after the conversion would no longer be reflected in that data block
* For ``\r`` (the two characters backslash and ``r``) and CR in messages for sending synchronous message, the value read by the testing framework changes depending on the ``messagingTestDataParser`` setting of the project. If the setting and the value of ``<sendSyncInterpretsLineSeparator>`` do not match, the values change before and after conversion. If ``<sendSyncInterpretsLineSeparator>`` is omitted, a warning is issued that the values may change (:ref:`Line breaks in messages for sending synchronous message <testdata_converter-send_sync_line_separator>`)
* If a field data type notation cannot be converted with the field data type conversion table (``dataTypeMapping``), a warning is issued, the notation is output as is, and the conversion continues. This tool outputs the field data type in its original notation rather than the notation produced by the conversion table, so conversion works even if the project replaces the conversion table with its own notations. Since this tool does not read the project's conversion table and checks notations against the built-in conversion table of the testing framework, the project's own notations result in a warning even if they are in the project's conversion table. The warning is also issued when a value that is not a field data type is read. For example, if the item names of the framework control header of messages have been changed from the defaults but ``<fwHeaderFields>`` is not specified, the item name row is read as the field name row, and the field name row of the body is read as the data type row (see the plugin setting ``<fwHeaderFields>``). The warning includes the path of the source (the Excel file for Excel format, or the directory for YAML format) and the notation that could not be converted. For the same notation in the same source, the warning is issued only once. If the project's own notations are simply not in the conversion table, the warning can be ignored
* Warnings of this tool are output as Maven ``[WARNING]``. If a test fails after conversion, look for ``[WARNING]`` lines in the output at the time of conversion. If ``-q`` is specified for Maven, warnings are not output, so in that case, remove ``-q`` and convert again

.. _testdata_converter-unconvertible:

Test data that cannot be converted
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This tool aborts the conversion in the following cases, because the data cannot be converted with the same meaning as in the testing framework or cannot be represented in the target format. The exception message includes the data block or name that caused it. Even if the conversion is aborted, the files written up to that point remain.

* In Excel format, the group ID of a data block contains ``=`` (for example, ``SETUP_TABLE[a=b]=FOO``). The conversion is aborted regardless of the data type. ``=`` cannot be used in group IDs (see :ref:`Selecting data by group ID <testdata_notation-group_id>`). If ``group_id`` in YAML format contains ``=``, the conversion is aborted by schema validation during reading
* ``.xls`` and ``.xlsx`` files that differ only in extension (for example, ``A.xls`` and ``A.xlsx``) exist in the same directory under the input directory. This is because the testing framework reads the ``.xls`` file first and does not read the ``.xlsx`` file. The conversion is aborted even if one of them is excluded with ``<includes>`` or ``<excludes>``
* The field length (``length``) is omitted in a fixed-length file or message in YAML format, or a length is written for a field of a variable-length file. This is because, in the notation, a length is required for each field in fixed-length data, and Excel format has no row for writing lengths in variable-length data
* When writing to Excel format, the name of a YAML file that becomes a sheet name (excluding the extension) exceeds 31 characters. This is because the maximum length of an Excel sheet name is 31 characters. The conversion is also aborted if YAML files whose names differ only in case are in the same directory, because they become the same sheet name in Excel
* When writing to Excel format, the second or subsequent record of a file or message has no record type (``record_type``). This is because, in Excel format, a row without a record type is read as a data row of the preceding record. Record types written as ``default`` or ``Default`` are also treated as not present
* When writing to Excel format, a name such as a column name or field name starts with ``//``. This is because, in Excel format, cells starting with ``//`` are skipped as comments

.. _testdata_converter-setup:

Setup
--------------------------------------------------
This tool runs as a Maven plugin. To set it up, add the plugin to pom.xml.

.. code-block:: xml

  <build>
    <plugins>
      <!-- Test Data Conversion Tool -->
      <plugin>
        <groupId>com.nablarch.framework</groupId>
        <artifactId>nablarch-testing-converter</artifactId>

        <!--
        Specify the version of this tool included in the Nablarch version you use.
        This example specifies 1.0.0, which is included in 6u4.
        -->
        <version>1.0.0</version>

      </plugin>
    </plugins>
  </build>

Always write ``<version>`` for the plugin. The Nablarch BOM (``nablarch-bom``) manages only the versions of dependencies and does not manage plugin versions. If ``<version>`` is omitted, Maven issues a warning, and the version used is not fixed.

How to use
--------------------------------------------------
Complete the steps in :ref:`Setup <testdata_converter-setup>` beforehand.

This tool recursively searches under the input directory and writes to the output directory while preserving the paths relative to the input directory. If the source is in Excel format, both files with the extension ``.xls`` and files with the extension ``.xlsx`` are processed. Since Excel format and YAML format group data sections differently, the structure of the output corresponds as follows.

.. list-table::
  :class: white-space-normal
  :widths: 22,39,39
  :header-rows: 1

  * - Conversion direction
    - Input
    - Output
  * - Excel format to YAML format
    - Excel file ``foo/bar.xlsx``
    - Directory ``foo/bar/`` and ``<sheet name>.yaml`` files under it
  * - YAML format to Excel format
    - Directory ``foo/bar/``
    - Excel file ``foo/bar.xlsx`` and a sheet for each data section in it

Data is always written to Excel format as ``.xlsx``, regardless of the extension of the source. If an ``.xls`` file with the same name (``foo/bar.xls`` in the above example) exists in the output destination, the conversion is aborted regardless of the overwrite setting. This is because the testing framework reads the ``.xls`` file with the same name before the ``.xlsx`` file, so the written ``.xlsx`` file would no longer be read. Delete the ``.xls`` file or specify a different output directory.

.. important::

  When writing to YAML format, this tool only writes a YAML file for each data section and does not delete other files in the output directory. If you delete or rename sheets in the source test data in Excel format and then convert again, the YAML files of the original sheets remain. If the remaining files are converted to Excel format, the deleted sheets are restored. If such files remain, this tool issues a warning that includes their file names. After deleting or renaming sheets, delete the corresponding directory in the output directory before converting.

Run the conversion
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Run the ``convert`` goal. The following example writes test data in YAML format to the same directory as the test data in Excel format.

.. code-block:: bash

  mvn com.nablarch.framework:nablarch-testing-converter:convert \
    -Dnablarch-testing-converter.from=xls \
    -Dnablarch-testing-converter.to=yaml \
    -Dnablarch-testing-converter.input=src/test/java/com/example/batch \
    -Dnablarch-testing-converter.output=src/test/java/com/example/batch

The parameters that can be specified are as follows. All of them can be specified either with the ``-D`` option on the command line or in ``<configuration>`` of pom.xml. The element name used in pom.xml is the parameter name without ``nablarch-testing-converter.``.

.. list-table::
  :class: white-space-normal
  :widths: 42,10,12,36
  :header-rows: 1

  * - Parameter
    - Required
    - Default
    - Description
  * - ``nablarch-testing-converter.from``
    - ○
    -
    - Source format. Specify ``xls`` or ``yaml``
  * - ``nablarch-testing-converter.to``
    - ○
    -
    - Target format. Specify ``xls`` or ``yaml``
  * - ``nablarch-testing-converter.input``
    - ○
    -
    - Input directory
  * - ``nablarch-testing-converter.output``
    - ○
    -
    - Output directory
  * - ``nablarch-testing-converter.overwrite``
    -
    - ``false``
    - Whether to overwrite a file with the same name in the output destination. If ``false``, the conversion is aborted when a file with the same name exists. Even if ``true``, the conversion is aborted when a file to be output is the input file itself

Settings that narrow down the conversion targets are written in ``<configuration>`` of pom.xml. Each of them can be specified multiple times, with one entry per child element.

.. list-table::
  :class: white-space-normal
  :widths: 24,76
  :header-rows: 1

  * - Setting
    - Description
  * - ``<includes>``
    - Glob patterns for the conversion targets. Write them in the child element ``<include>``. They are evaluated against paths relative to the input directory. The evaluation target is the Excel file when the source is in Excel format, and the directory that contains the YAML files when the source is in YAML format. If omitted, all files are processed
  * - ``<excludes>``
    - Glob patterns to exclude from the conversion targets. Write them in the child element ``<exclude>``. The evaluation target is the same as for ``<includes>``. If omitted, nothing is excluded
  * - ``<excludeSheets>``
    - Sheet names to exclude from the conversion targets. Write them in the child element ``<excludeSheet>``. Used to exclude sheets that do not follow the test data notation (such as sheets for notes or work). Ignored when the source is in YAML format because there is no concept of sheets. If omitted, nothing is excluded

.. code-block:: xml

  <plugin>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing-converter</artifactId>
    <version>1.0.0</version>
    <!-- Write inside <build><plugins> -->
    <configuration>
      <excludeSheets>
        <excludeSheet>abnormalCase</excludeSheet>
      </excludeSheets>
    </configuration>
  </plugin>

When converting test data of messages, write the following settings in ``<configuration>`` of pom.xml according to the project settings. Since this tool does not read the project's environment configuration files or the component configuration files for testing, the same content must be written here. Neither needs to be written if the project uses the default settings.

.. list-table::
  :class: white-space-normal
  :widths: 24,76
  :header-rows: 1

  * - Setting
    - Description
  * - ``<fwHeaderFields>``
    - Item names of the framework control header. Write them one by one in the child element ``<fwHeaderField>``. Projects that have changed the item names of the framework control header from the defaults write the item names specified in ``reader.fwHeaderfields`` of the environment configuration file. When specified, this replaces the default item names (``requestId``, ``userId``, ``resendFlag``, and ``resultCode``), so if the default item names are also used, write them as well. Item names cannot contain commas or leading and trailing spaces. If omitted, conversion is performed with the default item names. If this is not specified even though the item names of the framework control header have been changed from the defaults, in conversion from Excel format to YAML format, the row of item names that are not in the defaults is read as the field name row, and the data is converted with an incorrect structure. For messages whose body has two or more fields, the number of field names and the number of field data types usually do not match, and the conversion is aborted (the exception message does not mention that this setting is missing). For messages whose body has one field, only a warning that the field data type notation is not in the conversion table is issued, and the conversion succeeds. If a test that uses the converted YAML files fails schema validation, check the warnings issued during conversion and this setting. In conversion from YAML format to Excel format, if item names that are not in the defaults are written in ``fw_header``, the conversion is aborted as an unknown key. This setting applies only to messages, not to files
  * - ``<sendSyncInterpretsLineSeparator>``
    - Whether ``LineSeparatorInterpreter`` is set in the parser (``messagingTestDataParser``) that reads messages for sending synchronous message (request messages and response messages of the subfunction unit test). Projects that have not set it specify ``false``. For details, see :ref:`Line breaks in messages for sending synchronous message <testdata_converter-send_sync_line_separator>`

.. code-block:: xml

  <configuration>
    <fwHeaderFields>
      <fwHeaderField>requestId</fwHeaderField>
      <fwHeaderField>userId</fwHeaderField>
      <fwHeaderField>resendFlag</fwHeaderField>
      <fwHeaderField>resultCode</fwHeaderField>
      <fwHeaderField>addHeader</fwHeaderField>
    </fwHeaderFields>
    <!-- Write only in projects that have not set LineSeparatorInterpreter in messagingTestDataParser -->
    <sendSyncInterpretsLineSeparator>false</sendSyncInterpretsLineSeparator>
  </configuration>

.. _testdata_converter-send_sync_line_separator:

Line breaks in messages for sending synchronous message
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Whether ``\r`` (the two characters backslash and ``r``) in test data in Excel format is converted to a line break (CR) when the testing framework reads it is determined by the settings of the parser that reads the test data. A parser with ``LineSeparatorInterpreter`` set converts it to CR, and a parser without it reads it as the two characters. Messages for sending synchronous message (request messages and response messages of the subfunction unit test) are read by the parser that the project has registered with the name ``messagingTestDataParser``. In projects that have not set ``LineSeparatorInterpreter`` in this parser, ``\r`` is read as the two characters. The configuration example shown in :ref:`Configure reading of test data for sending synchronous message and HTTP send message <deal_unit_test_setting_http_messaging-send_sync_test_data>` does not set ``LineSeparatorInterpreter`` in this parser.

Since this tool cannot read the project settings, specify the parser setting with ``<sendSyncInterpretsLineSeparator>``. This setting applies only to messages for sending synchronous message. Table data, files, ``MESSAGE``, and so on are read with ``\r`` converted to CR, regardless of this setting.

.. list-table::
  :class: white-space-normal
  :widths: 20,40,40
  :header-rows: 1

  * - Value
    - Excel format to YAML format
    - YAML format to Excel format
  * - ``true`` (when omitted)
    - ``\r`` is converted to CR and written
    - CR is converted to ``\r`` and written. ``\r`` (two characters) is written as the two characters, so when read by a parser with ``LineSeparatorInterpreter`` set, it becomes CR and the value changes (no warning is issued in this case)
  * - ``false``
    - ``\r`` is written as the two characters
    - CR is written as CR without being converted to ``\r``. ``\r`` (two characters) is written as the two characters

``true`` corresponds to a parser with ``LineSeparatorInterpreter`` set, and ``false`` corresponds to a parser without it. If the parser setting and this value match, the values read by the testing framework are the same before and after conversion. If they do not match, the values change.

If this setting is omitted, the conversion is performed in the same way as ``true``, but a warning is issued that the values may change: from Excel format to YAML format when a cell of a message contains ``\r``, and from YAML format to Excel format when a value contains CR. If ``true`` or ``false`` is specified, no warning is issued.

.. important::

  When ``false`` is specified, if ``\r`` (two characters) is included in a field name or identifier value (after ``=`` in the identifier row; the request ID) of a message of sending synchronous message, the conversion from Excel format to YAML format is aborted. This is because these are always read through ``LineSeparatorInterpreter``. If it is included in a record type, the conversion is not aborted, and it is output as CR.

  In addition, regardless of whether ``true`` or ``false`` is specified, if a value is exactly the string ``_x000D_``, it is read as CR after conversion from YAML format to Excel format. This is because this string represents CR in Excel files.

.. _testdata_converter-master_data:

Convert master data files
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The master data file (``MASTER_DATA.xlsx``) of the :ref:`Master Data Input Tool <master_data_tool>` can also be converted from Excel format to YAML format in the same way as the test data of automated tests. However, since the files read by the Master Data Input Tool are placed differently from the test data of automated tests, relocate the converted YAML files.

* When ``MASTER_DATA.xlsx`` is converted, a ``<sheet name>.yaml`` file for each sheet is written under the directory ``MASTER_DATA/`` (as in the output structure for each conversion direction in "How to use")
* The Master Data Input Tool reads files directly under ``masterdata.dir`` that match the pattern specified in ``masterdata.file``. Relocate ``MASTER_DATA/<sheet name>.yaml`` directly under ``masterdata.dir`` with a name that matches ``MASTER_DATA*.yaml`` (for example, ``MASTER_DATA_<sheet name>.yaml``). Set ``masterdata.file`` to ``MASTER_DATA*.yaml``
* In YAML format, one file is one data section. Therefore, multiple sheets in Excel format are split into multiple files
* Converting the ``MASTER_DATA*.yaml`` files placed directly under ``masterdata.dir`` back into a single ``MASTER_DATA.xlsx`` is not supported (the conversion can be performed, but the output is not ``MASTER_DATA.xlsx`` but an Excel file named after the input directory)

.. _testdata_converter-xls_format:

Format the Excel format output
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When writing to YAML format, this tool only writes according to the notation and has no formatting settings. This is because the output is assumed to be read by AI agents. When writing to Excel format, the output is formatted for readability with decorations and a layout for each row type, on the assumption that people view and edit it. This formatting can be changed with settings, and the default values are applied to items that are not set.

The items that can be set and their default values are as follows. Background colors are specified with the enumeration constant names of ``IndexedColors`` of Apache POI (see `List of IndexedColors (external site) <https://poi.apache.org/apidocs/dev/org/apache/poi/ss/usermodel/IndexedColors.html>`_).

.. list-table::
  :class: white-space-normal
  :widths: 30,20,50
  :header-rows: 1

  * - Setting
    - Default
    - Description
  * - ``testShotsHeaderColor``
    - ``LIME``
    - Background color of the header row of the test shot list (the data block of ``LIST_MAP`` whose identifier is ``testShots``)
  * - ``setupHeaderColor``
    - ``PALE_BLUE``
    - Background color of the header row of ``SETUP_TABLE``, ``SETUP_FIXED``, and ``SETUP_VARIABLE``
  * - ``expectedHeaderColor``
    - ``LIGHT_YELLOW``
    - Background color of the header row of data blocks that start with ``EXPECTED_`` and data blocks that start with ``RESPONSE_``
  * - ``otherHeaderColor``
    - ``LAVENDER``
    - Background color of the header row of ``MESSAGE`` and ``LIST_MAP`` (whose identifier is other than ``testShots``)
  * - ``markerColumnColor``
    - ``LIGHT_ORANGE``
    - Background color of the marker column (``[EMPTY]``) synthesized for data blocks with zero column names. Marker columns that were originally in the input are not included in the intermediate model, so they are not colored
  * - ``autoColumnWidth``
    - ``true``
    - Whether to automatically adjust the column width to the maximum number of characters of the values in each column
  * - ``maxColumnWidthChars``
    - ``20``
    - Maximum number of characters when the column width is adjusted automatically. Specify 1 or more
  * - ``drawBlockBorder``
    - ``true``
    - Whether to draw thin borders around the outside of data blocks
  * - ``drawCellBorder``
    - ``true``
    - Whether to draw borders between cells in data blocks
  * - ``displayGridlines``
    - ``false``
    - Whether to display the gridlines of the sheet
  * - ``blankRowsBetweenBlocks``
    - ``1``
    - Number of blank rows inserted between data blocks. Specify 0 or more

Add ``<xlsOutput>`` to ``<configuration>`` of pom.xml, and write the setting names as element names.

.. code-block:: xml

  <plugin>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing-converter</artifactId>
    <version>1.0.0</version>
    <!-- Write inside <build><plugins> -->
    <configuration>
      <xlsOutput>
        <setupHeaderColor>AQUA</setupHeaderColor>
        <drawCellBorder>false</drawCellBorder>
        <blankRowsBetweenBlocks>2</blankRowsBetweenBlocks>
      </xlsOutput>
    </configuration>
  </plugin>
