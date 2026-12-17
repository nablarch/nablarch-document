.. _testdata_setting:

Test Data Settings (Format, Location, and Omitting Descriptions)
==================================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
Test data settings are settings related to the format and location of test data and to omitting descriptions, and are common regardless of the type of test. No settings are required if you use the default, in which test data in Excel format is placed under ``src/test/java``.

How to use
--------------------------------------------------

.. _testdata_setting-yaml:

Change the test data format to YAML
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
By default, test data is read in Excel format. No settings are required when writing in Excel format.

When writing in YAML format, add ``nablarch-testing-yaml`` to the dependencies. The class that parses test data in YAML format is provided by this module.

.. code-block:: xml

  <!-- Test data in YAML format -->
  <dependency>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing-yaml</artifactId>
    <scope>test</scope>
  </dependency>

In addition, replace the component ``testDataParser``, which parses test data, with :java:extdoc:`YamlTestDataParser <nablarch.test.core.reader.YamlTestDataParser>`. The default settings ``nablarch/test/test-data.xml`` imported by the :ref:`component configuration file for testing <testing_framework_introduction-test_component_config>` import ``nablarch/test/test-data-interpreter.xml``. Five classes that interpret special notations (Interpreters) are defined in this file. In YAML format, specify only the following two of them in ``interpreters``.

Since ``testDataParser`` is a single component, test data in Excel format and in YAML format cannot be mixed in one project. Convert existing test data in Excel format to YAML format with the :ref:`Test Data Conversion Tool <testdata_converter>`.

- ``dateTimeInterpreter`` … Converts ``${systemTime}``, ``${updateTime}``, and ``${setUpTime}`` to a date and time
- ``compositeInterpreter`` … Converts ``${character type,number of characters}`` to a string of that character type

Specify ``dateTimeInterpreter`` and then ``compositeInterpreter`` in ``interpreters``, in this order.

The remaining three (``nullInterpreter``, ``quotationTrimmer``, and ``lineSeparatorInterpreter``) are for reading null, double quotes, and line breaks from Excel cell values. In YAML, the syntax plays that role, so do not specify them.

.. code-block:: xml

  <!-- Component that parses test data -->
  <component name="testDataParser" class="nablarch.test.core.reader.YamlTestDataParser">
    <property name="dbInfo" ref="dbInfo"/>
    <property name="interpreters">
      <list>
        <component-ref name="dateTimeInterpreter"/>
        <component-ref name="compositeInterpreter"/>
      </list>
    </property>
  </component>

For ``dbInfo``, specify an implementation of :java:extdoc:`DbInfo <nablarch.test.core.db.DbInfo>` that gets the primary keys, column names, and column types of tables from the database metadata. Since a component with this name is not included in ``nablarch/test/test-data.xml``, register an implementation such as :java:extdoc:`GenericJdbcDbInfo <nablarch.test.core.db.GenericJdbcDbInfo>` with the name ``dbInfo`` in the component configuration file for testing.

Do not specify ``testDataReader``. :java:extdoc:`YamlTestDataParser <nablarch.test.core.reader.YamlTestDataParser>` reads YAML files directly and does not use this setting.

.. important::

  In tests that reinitialize the system repository with ``diConfig`` of the test shot list (request unit tests of Nablarch batch applications and of messaging), if the test target uses sending synchronous message or HTTP send message, also configure ``testDataParser`` in the file specified in ``diConfig``. This is because the test data of response messages is read by ``testDataParser`` in the ``diConfig`` file while the test target is executed.

.. _testdata_setting-base_dir:

Change the location from which test data is read
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
By default, test data is read from under ``src/test/java``. To change the location to match the directory structure of the project, set ``nablarch.test.resource-root`` in the environment configuration file. Specify a path relative to the current directory at test execution as the value.

.. code-block:: properties

  nablarch.test.resource-root=path/to/test-data-dir

Multiple locations can be specified separated by semicolons (``;``).

.. code-block:: properties

  nablarch.test.resource-root=test/online;test/batch

.. important::

  If test data with the same name exists in multiple directories, the first one found is read.

.. _testdata_setting-column_default_values:

Change the default values of omitted table columns
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When the description of a column is omitted in database preparation data or in ``EXPECTED_COMPLETE_TABLE``, the column is treated as having a default value according to its column type (see :ref:`Omit columns <testdata_notation-column_omission>`). These default values can be changed with :java:extdoc:`BasicDefaultValues <nablarch.test.core.db.BasicDefaultValues>`. Specify it in the ``defaultValues`` property of the component that parses test data.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,35,40

  * - Setting item name
    - Description
    - Values that can be specified
  * - ``charValue``
    - Default value of string types. For fixed-length string types (CHAR and NCHAR), a string in which the specified value is repeated as many times as the column length is used
    - A single ASCII character
  * - ``numberValue``
    - Default value of numeric types. If a value exceeding the column length is specified, the value cut out from the beginning by the column length is used
    - 0 or a positive integer
  * - ``dateValue``
    - Default value of date types
    - JDBC timestamp escape format (``yyyy-mm-dd hh:mm:ss.fffffffff``)

An example is shown below.

.. code-block:: xml

  <!-- TestDataParser -->
  <component name="testDataParser" class="nablarch.test.core.reader.BasicTestDataParser">
    <!-- Database information -->
    <property name="dbInfo" ref="dbInfo"/>
    <!-- Default values of the database -->
    <property name="defaultValues">
      <component class="nablarch.test.core.db.BasicDefaultValues">
        <property name="charValue" value="a"/>
        <property name="numberValue" value="1"/>
        <property name="dateValue" value="2000-01-01 12:34:56.123456789"/>
      </component>
    </property>
    <!-- Omitted -->
  </component>

.. _testdata_setting-directive_defaults:

Configure the default values of directives
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
If the file directives are standardized to some extent within the system, the same directives are described repeatedly in each file data block. By registering default values in map format in the component configuration file, this description can be omitted. In the ``name`` attribute of the map, specify the following name according to the type of file to which the default values are applied.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,60

  * - Target file type
    - ``name`` attribute
  * - Common
    - ``defaultDirectives``
  * - Fixed-length file
    - ``fixedLengthDirectives``
  * - Variable-length file
    - ``variableLengthDirectives``

An example is shown below.

.. code-block:: xml

  <!-- Default values of directives (common) -->
  <map name="defaultDirectives">
    <entry key="text-encoding" value="Windows-31J"/>
  </map>

  <!-- Default values of directives (fixed-length file) -->
  <map name="fixedLengthDirectives">
    <entry key="record-separator" value="NONE"/>
  </map>

  <!-- Default values of directives (variable-length file) -->
  <map name="variableLengthDirectives">
    <entry key="quoting-delimiter" value="&quot;"/>
    <entry key="record-separator" value="CRLF"/>
  </map>

The common default values are applied first, and the default values for each file type are applied after that. If the same directive is set in both, the setting for the file type takes effect. Directives described in an individual file data block take precedence over any default value.

The directive keys that can be specified are determined for each file type, and specifying any other key name results in an error. Since ``defaultDirectives`` is applied to both fixed-length files and variable-length files, set only keys that are valid for both types as common default values. If a key that exists for only one of the types is set, an error occurs when test data of the other type is read. For the list of directive keys, see :ref:`Write file data <testdata_notation-file_data>`.

.. _testdata_setting-test_data_types:

Register field data types for testing unsigned and signed numbers
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
For fields of a fixed-length file whose field data type is unsigned number (符号無数値, type symbol ``X9``) or signed number (符号付数値, type symbol ``SX9``), describe the representation in the fixed-length file, including padding characters and signs, in the test data as it is. For how to describe them, see :ref:`Write file data <testdata_notation-file_data>`.

To use the description in the test data as it is, register field data types for testing. If a field data type whose name is the type symbol prefixed with ``TEST_`` is registered, the testing framework uses that type instead of the original type. When :java:extdoc:`StringDataType <nablarch.test.core.file.StringDataType>` is assigned to ``TEST_X9`` and ``TEST_SX9``, the description in the test data is input and output as it is, without conversion as a number.

.. important::

  When ``convertorTable`` is configured, the field data type mapping table is replaced with the content specified here. If only the field data types for testing are described, the other field data types can no longer be used, so also describe the content of the default mapping table.

.. code-block:: xml

  <component name="fixedLengthConvertorSetting"
             class="nablarch.core.dataformat.convertor.FixedLengthConvertorSetting">
    <property name="convertorTable">
      <map>
        <!-- Default mapping table -->
        <entry key="X" value="nablarch.core.dataformat.convertor.datatype.SingleByteCharacterString"/>
        <entry key="N" value="nablarch.core.dataformat.convertor.datatype.DoubleByteCharacterString"/>
        <entry key="XN" value="nablarch.core.dataformat.convertor.datatype.ByteStreamDataString"/>
        <entry key="Z" value="nablarch.core.dataformat.convertor.datatype.ZonedDecimal"/>
        <entry key="SZ" value="nablarch.core.dataformat.convertor.datatype.SignedZonedDecimal"/>
        <entry key="P" value="nablarch.core.dataformat.convertor.datatype.PackedDecimal"/>
        <entry key="SP" value="nablarch.core.dataformat.convertor.datatype.SignedPackedDecimal"/>
        <entry key="B" value="nablarch.core.dataformat.convertor.datatype.Bytes"/>
        <entry key="X9" value="nablarch.core.dataformat.convertor.datatype.NumberStringDecimal"/>
        <entry key="SX9" value="nablarch.core.dataformat.convertor.datatype.SignedNumberStringDecimal"/>
        <entry key="pad" value="nablarch.core.dataformat.convertor.value.Padding"/>
        <entry key="encoding" value="nablarch.core.dataformat.convertor.value.UseEncoding"/>
        <entry key="_LITERAL_" value="nablarch.core.dataformat.convertor.value.DefaultValue"/>
        <entry key="number" value="nablarch.core.dataformat.convertor.value.NumberString"/>
        <entry key="signed_number" value="nablarch.core.dataformat.convertor.value.SignedNumberString"/>
        <entry key="replacement" value="nablarch.core.dataformat.convertor.value.CharacterReplacer"/>

        <!-- Field data types for testing -->
        <entry key="TEST_X9" value="nablarch.test.core.file.StringDataType"/>
        <entry key="TEST_SX9" value="nablarch.test.core.file.StringDataType"/>
      </map>
    </property>
  </component>

Expansion example
--------------------------------------------------

.. _testdata_setting-test_data_converter:

Implement test data conversion processing
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
By default, values described in the test data of a message are only converted to byte strings with the encoding specified in the test data directive ``text-encoding``. For example, if URL-encoded data is received from an external system, URL-encoded values would have to be described in the test data, which is not practical in terms of readability, maintainability, and work efficiency. The testing framework provides a means to apply routine conversion processing to the test data that has been read.

To extend it, implement :java:extdoc:`TestDataConverter <nablarch.test.core.file.TestDataConverter>`. The architect prepares one for each data format, such as XML or JSON, as needed. Implement the following two methods.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 35,65

  * - Method
    - What to implement
  * - ``convertData``
    - Converts the data described in the test data to an arbitrary value
  * - ``createDefinition``
    - Dynamically generates the layout definition corresponding to the converted data

Register the implemented class in the component configuration file for testing with a component name that starts with ``TestDataConverter_``. For the part following ``TestDataConverter_``, use the value specified in the test data directive ``file-type``.

.. code-block:: xml

  <!-- Test data converter -->
  <component name="TestDataConverter_FormUrlEncoded"
             class="please.change.me.test.core.file.FormUrlEncodedTestDataConverter"/>

The registered converter is applied to test data of messages whose ``file-type`` is ``FormUrlEncoded``. If a converter that performs URL encoding is implemented, values described in Japanese as they are in the test data are handled in the same way as if URL-encoded values were described.

.. tip::

  The value of ``file-type`` also affects how response messages are asserted. For details, see :ref:`Write messaging data <testdata_notation-messaging_data>`, which also describes how to write the test data of messages.
