.. _testdata_notation:

How to Write Test Data
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

.. _testdata_notation-overview:

Function overview
--------------------------------------------------
This page describes the specification of the test data that the testing framework reads. The structure of test data and the rules for interpreting values are common to the Excel format and the YAML format. Where the notation differs between the formats, it is shown separately for the Excel format and the YAML format. For examples, see :ref:`Test Data Examples <testdata_examples>`.

.. _testdata_notation-structure:

Structure of test data
--------------------------------------------------
Test data consists of a hierarchy of data containers, data sections, and data blocks.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 16,40,22,22

  * - Level
    - Meaning
    - Excel format
    - YAML format
  * - Data container
    - All the test data for one test class. Give it the same name as the test class
    - One Excel file
    - One directory
  * - Data section
    - The unit in which data is read separately. The test code specifies it by name
    - One sheet. The name is the sheet name
    - One YAML file. The name is the file name without the extension
  * - Data block
    - A set of data for one purpose. Identified by the data type and the identifier value
    - A rectangular range that starts with the data type
    - One entry under a top-level key

This section describes the correspondence between test classes and test data, the data blocks that coexist in a data section and the data types that indicate their purposes, and the group IDs used when placing multiple data blocks of the same data type.

.. _testdata_notation-file_structure:

Correspondence between test classes and test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Preparation data for the database, comparisons of database search results, and so on are more readable and easier to edit when written in tabular form than when expressed in Java source code. For this reason, the testing framework adopts an approach in which this data is written in files separate from the test code (Excel files or YAML files).

A data container corresponds one-to-one to a test class. The placement of files and the correspondence between data containers and data sections differ by format, and are described below for the Excel format and the YAML format respectively.

.. image:: images/testdata_notation/testdata_layout.png
  :scale: 100

When writing test data, keep the following in mind regardless of the format.

.. important::

  Write test data so that the results do not change depending on the execution order of test methods. The results must be the same whether the class is run alone or together with others. Because the testing framework commits during test execution, the contents of the database may change due to preceding or following tests. Therefore, all preconditions required by a test class must be prepared with the test data in that test class. This prevents accidental successes and failures caused by the execution order, and ensures that the preconditions can be understood just by looking at the test data or the source code.

.. tip::

  For tables that are basically read-only, such as master data, it is a good idea to prepare a common test data file, write the data in it, and reuse it across the entire project. If the data is inserted only once before test execution, or tests are run on the assumption that it has already been prepared, the test data is easier to maintain and the tests run faster.

  Using :ref:`gsp-dba-maven-plugin <gsp-maven-plugin>` is recommended for inserting master data. In addition, :ref:`Master Data Recovery Function <master_data_restore>` automatically restores changes made to master data during test execution to their original state when the test ends. This allows even tests that change master data to run without affecting other tests.

.. rubric:: For Excel format

One Excel file (``.xls`` or ``.xlsx``) with the same name as the test class corresponds to the data container, and one sheet corresponds to a data section.

It is recommended to place the file in the same directory as the test code, with the same name as the test code and only the extension changed. This allows the test data to be read without the test class explicitly specifying a directory name or file name.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,35,35

  * - File type
    - Directory
    - File name
  * - Test source file
    - ``src/test/java/com/example/db/``
    - ``ExampleDbAccessTest.java``
  * - Excel file
    - Same as above
    - ``ExampleDbAccessTest.xlsx``

For Excel sheets as well, it is recommended to prepare one sheet per test method and give the sheet the same name as the test method. For example, the sheet name corresponding to the test method ``testInsert()`` is ``testInsert``.

.. tip::

  The correspondence between sheet names and test method names is a "recommendation", not a "constraint", and the framework works correctly even if they differ. However, if you adopt your own naming convention, apply it consistently within the project.

All Excel cells must be formatted as text. It is a good idea to set the cells in the target range to text format before you start. Borders and cell colors are optional; adding them can be expected to improve review quality and maintainability.

.. important::

  If data is written in an Excel file in a format other than text, Excel automatically converts the cell values (for example, with the number format, the leading ``0`` disappears and ``0001`` becomes ``1``, and with the date format, the display format changes), so the data cannot be read correctly.

.. rubric:: For YAML format

One directory with the same name as the test class corresponds to the data container, and one YAML file corresponds to a data section.

As with the Excel format, it is recommended to give the directory that serves as the data container the same name as the test class and to place it in the same directory as the test code. Place each YAML file directly under that directory, named with the data section name plus the extension ``.yaml``. As with sheet names in the Excel format, it is recommended to give a data section the same name as the test method.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,35,35

  * - File type
    - Directory
    - File name
  * - Test source file
    - ``src/test/java/com/example/db/``
    - ``ExampleDbAccessTest.java``
  * - YAML file
    - ``src/test/java/com/example/db/ExampleDbAccessTest/``
    - ``testInsert.yaml``

.. important::

  The extension of a YAML file is ``.yaml``. Files with ``.yml`` are not read. Only the process that reads table preparation data (``setup_tables``) does not raise an error when the file is not found, and treats it as having no preparation data. Therefore, if the extension is wrong, the processes that read the test shot list and expected values throw a file-not-found exception, but the process that inserts preparation data ends without doing anything. In a class unit test, the test target is executed without the data being inserted, and an exception occurs only when the expected values are read. :ref:`Master Data Input Tool <master_data_tool>` throws an exception when it reads a ``.yml`` file.

YAML files conform to YAML 1.2. Note that one of the main differences from YAML 1.1 is that ``yes``, ``no``, ``on``, and ``off`` are treated as strings, not boolean values. A JSON Schema is defined for YAML test data, and it is bundled in the ``nablarch-testing-yaml`` jar as ``nablarch/test/ntf-testdata-yaml-schema.json``. Validation against this schema is performed during parsing.

In YAML files, always enclose every data value in ``rows:`` in double quotes. Write ``null`` without quotes only when you want a Java null. Values of schema structure keys, such as ``type:``, ``record_type:``, and ``path:``, do not need quotes. However, a value consisting only of digits (such as ``record_type: 1`` and ``path: 1``) is converted to a number and causes a schema validation error, so enclose it in double quotes.

.. important::

  Without quotes, SnakeYAML converts values to numbers or boolean values (for example, ``1`` becomes an integer and ``true`` becomes a boolean value), causing a schema validation error. A quoted ``"null"`` becomes a string. The double quotes enclosing a value are removed by the YAML parser, and any other double quotes remain as part of the value. Unlike the Excel format, the YAML format does not remove the outermost pair of double quotes enclosing the value.

  A value becomes a Java null when it is a lowercase ``null`` without quotes, or when no value is written (when nothing is written after ``:``, as in ``COL:``). ``NULL``, ``Null``, and ``~`` are treated as strings. To specify an empty string, write ``""``. In the Excel format, ``null`` is treated as null regardless of case, and an empty cell becomes an empty string, so be careful when transferring Excel format data by hand.

.. _testdata_notation-data_block_types:

Data blocks and data types
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Within one data section, data for three purposes (test shots, preparation data, and expected values) coexist as separate data blocks.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 15,45,40

  * - Purpose
    - Description
    - Main data blocks
  * - Test shot
    - An entry that represents one execution, such as sending a request or starting a batch
    - Test shot list (data type ``LIST_MAP``, ID ``testShots``)
  * - Preparation data
    - Data inserted into the database and files before test execution
    - ``SETUP_TABLE``, ``SETUP_FIXED``, ``SETUP_VARIABLE``, etc.
  * - Expected value
    - The state checked after test execution (database, output files, messages, search results, etc.)
    - ``EXPECTED_*``, ``RESPONSE_*``, etc.

The figure in :ref:`Correspondence between test classes and test data <testdata_notation-file_structure>` shows the storage hierarchy, in which a data container is divided into data sections and multiple data blocks coexist in each section.

A data type is a reserved word that indicates the purpose of a data block, and is the starting point of parsing. The notations for group IDs, the test shot list, file data, and messaging are all tied to data types. Among the rules for interpreting cell values and entry values, special notation and comments apply across all data types, and marker columns apply to data types that have a row of column names (table data and ``LIST_MAP``).

.. code-block:: text

  Data type (reserved word placed at the beginning of a data block)
  ├── Group ID         … identifies data blocks of the same kind
  ├── Test shot list   … testShots
  ├── File data        … field definitions for fixed-length and variable-length files
  └── Messaging        … messages and framework control headers

  Special notation and comments (value interpretation rules) apply across all of the data types above.
  Marker columns (a value interpretation rule) apply to the data types that have a row of column names
  (SETUP_TABLE, EXPECTED_TABLE, EXPECTED_COMPLETE_TABLE, and LIST_MAP).

Of these, group IDs are covered in :ref:`Selecting data by group ID <testdata_notation-group_id>`, and the test shot list, file data, and messaging, as well as the value interpretation rules (special notation, comments, and marker columns), are covered under :ref:`How to use <testdata_notation-usage>`.

The following 13 data types are available.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,35,35

  * - Data type
    - Purpose
    - When there are multiple data blocks with the same ID
  * - ``SETUP_TABLE``
    - Table data registered in the database before test execution
    - All blocks in the same group are collected
  * - ``EXPECTED_TABLE``
    - Table data compared after test execution (omitted columns are excluded from comparison)
    - All blocks in the same group are collected
  * - ``EXPECTED_COMPLETE_TABLE``
    - Table data compared after test execution (omitted columns are compared as containing default values)
    - All blocks in the same group are collected
  * - ``LIST_MAP``
    - General-purpose data in key-value format (test shot list, expected values, etc.)
    - Only the first one is valid (the second and subsequent ones are ignored)
  * - ``SETUP_FIXED``
    - Fixed-length file for preparation
    - All blocks in the same group are collected
  * - ``EXPECTED_FIXED``
    - Fixed-length file that shows the expected values
    - All blocks in the same group are collected
  * - ``SETUP_VARIABLE``
    - Variable-length file for preparation
    - All blocks in the same group are collected
  * - ``EXPECTED_VARIABLE``
    - Variable-length file that shows the expected values
    - All blocks in the same group are collected
  * - ``MESSAGE``
    - Message data used in messaging tests (``setUpMessages`` or ``expectedMessages``)
    - Only the first one is valid (the second and subsequent ones are ignored)
  * - ``EXPECTED_REQUEST_HEADER_MESSAGES``
    - Fixed-length file that shows the expected values of request messages (header)
    - All are collected when a group ID is specified; only the first one is used when the ID is specified directly
  * - ``EXPECTED_REQUEST_BODY_MESSAGES``
    - Fixed-length file that shows the expected values of request messages (body)
    - All are collected when a group ID is specified; only the first one is used when the ID is specified directly
  * - ``RESPONSE_HEADER_MESSAGES``
    - Fixed-length file that shows response messages (header)
    - All are collected when a group ID is specified; only the first one is used when the ID is specified directly
  * - ``RESPONSE_BODY_MESSAGES``
    - Fixed-length file that shows response messages (body)
    - All are collected when a group ID is specified; only the first one is used when the ID is specified directly

A data block is identified by the combination of the data type and the identifier value (table name, file path, ID, etc.). How the identifier is written differs by format.

For examples, see :ref:`Data blocks and data types <testdata_examples-data_block_types>`.

.. rubric:: For Excel format

Write ``data type=identifier value`` in the first cell of the data block. The cell matches if it starts with the data type name (prefix match). Example: ``SETUP_TABLE=USER_MASTER``

Multiple data blocks of the same data type can be written in the same sheet. When there are multiple data blocks with the same data type and the same identifier value (ID), the column "When there are multiple data blocks with the same ID" in the data type list above shows which one is valid.

For examples, see :ref:`Data blocks and data types <testdata_examples-data_block_types>`.

.. rubric:: For YAML format

Use a dedicated top-level key for each data type. Keys are determined by exact match, and prefix matching does not occur. The correspondence is as follows.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 50,50

  * - Data type
    - YAML top-level key
  * - ``SETUP_TABLE``
    - ``setup_tables``
  * - ``EXPECTED_TABLE``
    - ``expected_tables``
  * - ``EXPECTED_COMPLETE_TABLE``
    - ``expected_complete_tables``
  * - ``LIST_MAP``
    - ``list_maps``
  * - ``SETUP_FIXED``, ``SETUP_VARIABLE``
    - ``setup_files``
  * - ``EXPECTED_FIXED``, ``EXPECTED_VARIABLE``
    - ``expected_files``
  * - ``MESSAGE``
    - ``messages``
  * - ``EXPECTED_REQUEST_HEADER_MESSAGES``
    - ``expected_request_header_messages``
  * - ``EXPECTED_REQUEST_BODY_MESSAGES``
    - ``expected_request_body_messages``
  * - ``RESPONSE_HEADER_MESSAGES``
    - ``response_header_messages``
  * - ``RESPONSE_BODY_MESSAGES``
    - ``response_body_messages``

.. code-block:: yaml

  setup_tables:
    - table: USER_MASTER
      rows:
        # ...

A top-level key cannot be duplicated in the same file. Place data of the same kind as a list under the same key.

For examples, see :ref:`Data blocks and data types <testdata_examples-data_block_types>`.

.. _testdata_notation-group_id:

Selecting data by group ID
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
To write multiple data blocks of the same data type in the same data section, distinguish them with group IDs. By referring to group IDs in the columns of the test shot list, you can use different preparation data and expected values for each test shot.

The following rules apply to specifying group IDs.

* A data block without a group ID belongs to the default group

  Data blocks that do not have a group ID form the default group. For a test shot whose group ID column in the test shot list is left blank, no data from any group is used.

* Data of the default group is also used, but only for table data blocks in tests of Nablarch batch applications and messaging

  For table data blocks (``SETUP_TABLE``, ``EXPECTED_TABLE``, and ``EXPECTED_COMPLETE_TABLE``), only in tests of Nablarch batch applications and messaging, specifying a group ID for a test shot causes the data of the default group to be used as well. In preparation data, if the same table exists in both the default group and the specified group, the data of the default group is inserted first, and then that table is inserted again with the data of the specified group. For tables in tests of web applications, only the data of the specified group ID is used, and data blocks without a group ID are not used.

  File data blocks (``SETUP_FIXED``, ``SETUP_VARIABLE``, ``EXPECTED_FIXED``, and ``EXPECTED_VARIABLE``) can be selected by group ID only in tests of Nablarch batch applications. Only the data of the specified group ID is used, and the data of the default group is not used together with it. In tests of web applications, file preparation data (``SETUP_FIXED`` and ``SETUP_VARIABLE``) cannot be selected by group ID. Regardless of the group ID specified for tables, only data blocks without a group ID are inserted for each test shot.

* The handling of ``default`` differs by processing architecture

  In tests of Nablarch batch applications and messaging, writing ``default`` in a column of the test shot list causes only data blocks without a group ID to be used. Data blocks with ``default`` written as the group ID are not used. In tests of web applications, ``default`` is also treated as an ordinary group ID, and data blocks with ``default`` written as the group ID are used.

* A group ID cannot contain ``=``

  In the Excel format, the part after the first ``=`` in the row that declares the data type is read as a value such as a table name or file path. Therefore, if a group ID contains ``=``, the table name or other value is not read correctly. In the YAML format, writing a value that contains ``=`` in ``group_id`` causes an error in schema validation during parsing. ``[``, ``]``, spaces, and full-width characters can be used in both formats.

The way data blocks are collected is predetermined for each data type.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 15,45,40

  * - Method
    - How blocks are selected
    - Applicable data types
  * - Single
    - Among the data blocks whose data type matches (in the Excel format, by prefix match of the data type name), the first one whose ID matches exactly is retrieved
    - ``LIST_MAP``, ``MESSAGE``, etc.
  * - Group
    - Multiple blocks with a matching group ID are collected. In the Excel format, this is determined by prefix match of ``data type + group ID + '='``, and in the YAML format, by exact match of the group ID
    - Tables, files, etc.

How group IDs are written differs by format.

For examples, see :ref:`Selecting data by group ID <testdata_examples-group_id>`.

.. rubric:: For Excel format

Append ``[group ID]`` immediately after the data type name. Example: ``SETUP_TABLE[case_001]=EMPLOYEE_TABLE``

.. important::

  When writing data for multiple data types or multiple group IDs, keep the data for each one together. Because the data in a sheet is read from top to bottom, if data of different data types or different group IDs is interleaved, reading may stop partway, and the test may succeed without detecting errors in the remaining data. For example, if ``EXPECTED_TABLE`` and ``EXPECTED_COMPLETE_TABLE`` are interleaved as shown below, only ``TABLE1`` is collected as ``EXPECTED_TABLE``, and the test succeeds even if the subsequent ``TABLE3`` contains errors.

  .. code-block:: text

    Incorrect (data types interleaved)
    EXPECTED_TABLE=TABLE1
    :
    EXPECTED_COMPLETE_TABLE=TABLE2
    :
    EXPECTED_TABLE=TABLE3
    :
    EXPECTED_COMPLETE_TABLE=TABLE4
    :

    Correct (grouped by data type)
    EXPECTED_TABLE=TABLE1
    :
    EXPECTED_TABLE=TABLE3
    :
    EXPECTED_COMPLETE_TABLE=TABLE2
    :
    EXPECTED_COMPLETE_TABLE=TABLE4
    :

  Similarly, when there are multiple blocks with the same group ID, keep them together. For example, when the preparation data for group ``case_001`` is split into two tables, ``EMPLOYEE`` and ``DEPT``, if the blocks are interleaved with ``case_002`` as shown below, only ``EMPLOYEE`` is collected for ``case_001``, and ``DEPT`` is not read, so the ``DEPT`` data is treated as empty.

  .. code-block:: text

    Incorrect (group IDs interleaved)
    SETUP_TABLE[case_001]=EMPLOYEE
    :
    SETUP_TABLE[case_002]=EMPLOYEE
    :
    SETUP_TABLE[case_001]=DEPT
    :

    Correct (grouped by group ID)
    SETUP_TABLE[case_001]=EMPLOYEE
    :
    SETUP_TABLE[case_001]=DEPT
    :
    SETUP_TABLE[case_002]=EMPLOYEE
    :

For examples, see :ref:`Selecting data by group ID <testdata_examples-group_id>`.

.. rubric:: For YAML format

Add a ``group_id:`` field to the entry.

.. code-block:: yaml

  setup_tables:
    - group_id: case01
      table: USER_MASTER
      rows:
        # ...

Because each top-level key is read independently, reading does not stop partway, unlike in the Excel format, even if different data blocks are interleaved.

.. important::

  For the messages for sending synchronous message (``expected_request_header_messages``, ``expected_request_body_messages``, ``response_header_messages``, and ``response_body_messages``), write entries with the same group ID together. These messages are sometimes read only by the identifier value (request ID), regardless of the group ID, as when the mockup class for subfunction unit tests reads them. In that case, the first of the entries with the same identifier value is read. When the data is converted to the Excel format with :ref:`Test Data Conversion Tool <testdata_converter>`, entries with the same group ID are written out together. Therefore, if there are entries with a different group ID or entries without a group ID between entries with the same group ID, the entry that is read when reading only by the identifier value may differ before and after the conversion.

For examples, see :ref:`Selecting data by group ID <testdata_examples-group_id>`.

.. _testdata_notation-usage:

How to use
--------------------------------------------------
This section shows how to write each target, namely the test shot list, ``LIST_MAP``, tables, files, and messaging, and then describes the rules for interpreting values (special notation, comments, marker columns, and empty entries).

.. _testdata_notation-test_shots:

Write the test shot list (testShots)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The test shot list (``testShots``) is a data block for executing each entry as one test shot. It is one of the data blocks that use the data type ``LIST_MAP``, and the notation of ``LIST_MAP`` itself is described below in :ref:`Write LIST_MAP data <testdata_notation-list_map>`. This section first shows the format of the ``testShots`` block itself and the required columns common to all processing architectures, and then describes the columns available for web applications and Nablarch batch applications, how to specify command line arguments for batches, and the columns available for messaging and entity validation, in that order.

For examples, see :ref:`Write the test shot list (testShots) <testdata_examples-test_shots>`.

Write the testShots block itself
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
``testShots`` is the reserved ID that represents the test shot list. The framework automatically reads the data block with this ID and executes each entry as one test shot. The former name ``testCases`` also works, but use ``testShots`` when creating new data. At least one entry in ``testShots`` is required to run a test.

In the **Excel format**, write it in the ``LIST_MAP=testShots`` data block. In the **YAML format**, write it in the ``id: testShots`` entry under ``list_maps:``.

Each row of ``testShots`` corresponds to one test shot. Some columns hold values directly, and others refer to the group ID or name of another data block (a ``LIST_MAP``, or a table, file, or message data block). The required columns and optional columns are defined for each processing architecture.

The required columns common to all processing architectures except entity validation are as follows. "Required" here means that the column itself must be defined; the value itself may be empty.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,75

  * - Column name
    - Description
  * - ``no``
    - Write the test shot number. Make it unique within the data section. Usually it is a sequential number starting from 1, but strings such as ``1-1`` can also be used. An error occurs if it is empty
  * - ``description``
    - Write a description of the test shot (the former name ``case`` is also accepted). An error occurs if neither is defined. In request unit tests of web applications, it is also used in the file name of the HTML dump that is output. The file name is ``<data section name>_Shot<test shot number>_<value of description>.html``. If the value contains characters that cannot be used in file names (such as line breaks and ``/``) or exceeds the OS limit on file name length, an ``IOException`` occurs during test execution
  * - ``expectedStatusCode``
    - Write the expected status code (the HTTP status code for web applications)

Write the columns for web applications
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
In addition to the common columns, the following columns can be used.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,60,15

  * - Column name
    - Description
    - Required
  * - ``context``
    - The name of the ``LIST_MAP`` that contains the request ID, user information, and HTTP method. Only one entry of that ``LIST_MAP`` is valid. Write the HTTP method in the ``HTTP_METHOD`` column of this ``LIST_MAP`` (if omitted, ``"POST"`` is used)
    - Required
  * - ``isValidToken``
    - Whether to set the token of the double submission prevention function. The token is set only when ``true`` is specified. Any other value (``false``, blank, ``1``, etc.) means that no token is set (evaluated with ``Boolean.parseBoolean``). For how to set and check the token, see :ref:`Set the token of the double submission prevention function <how_to_set_token_in_request_unit_test>`
    - Required
  * - ``cookie``
    - The ID of the ``LIST_MAP`` that contains the required cookie information. In that ``LIST_MAP``, write the cookie names as column names and the values to send in the first row (the second and subsequent rows are not used). If omitted, no cookies are sent
    -
  * - ``queryParams``
    - The ID of the ``LIST_MAP`` that contains the required query parameter information. In that ``LIST_MAP``, write the parameter names as column names and the values to send in the first row (the second and subsequent rows are not used). If omitted, no parameters are sent
    -
  * - ``setUpTable``
    - Collects the ``SETUP_TABLE`` blocks with the same group ID and INSERTs them. Skipped if empty
    -
  * - ``expectedMessageId``
    - The message ID expected to be output. If there are several, list them separated by commas. If this is blank and a message is output, the test fails
    -
  * - ``expectedSearch``
    - The ID of the ``LIST_MAP`` that contains the expected values to compare with the search result (``SqlResultSet``) that the test target stored in the request scope. Each row of the ``LIST_MAP`` corresponds in order to each row of the search result, and the framework checks that the number of rows and all column names and values match. The search result is retrieved from the request scope with the key ``searchResult``. This key can be changed with ``setSearchResultKey``. Skipped if empty
    -
  * - ``expectedTable``
    - The group ID of the expected tables. Verification is performed with the ``EXPECTED_TABLE`` and ``EXPECTED_COMPLETE_TABLE`` blocks with the same group ID. Skipped if empty
    -
  * - ``forwardUri``
    - Specify the expected forward destination URI. If not specified, the test verifies that no forward to a JSP occurs. For a test shot that expects a transition to the system error screen or authentication error screen, write the URI of the JSP that renders that screen
    - Required
  * - ``expectedContentLength``, ``expectedContentType``, ``expectedContentFileName``
    - The expected content length, content type, and file name in the content disposition, used in file download tests. Skipped if empty
    -
  * - ``expectedMessage``, ``responseMessage``
    - The group IDs of the expected request message and the response message to return when the test target uses sending synchronous message. If these are blank and the test target uses sending synchronous message, the test fails (if the column itself does not exist, no verification is performed)
    -
  * - ``expectedMessageByClient``, ``responseMessageByClient``
    - The group IDs of the expected request message and the response message to return when performing HTTP send message
    -

In addition to the columns of the test shot list, note the following.

* Write request parameters in a ``LIST_MAP`` with the ID ``requestParams``

  ``requestParams`` is not a column of ``testShots`` but a ``LIST_MAP`` with a reserved ID placed in the data section. Write the HTTP request parameters to send so that each row corresponds to a row of the test shot list. The rows are associated by their order: the test shot in the first row of the test shot list corresponds to the data in the first row of the request parameter table, and so on. To make the correspondence with test shots easy to see, it is a good idea to write the test shot number as a marker column (described below). Request parameters must always be written. Even when there are no request parameters, such as for a request that displays an initial screen, prepare ``LIST_MAP=requestParams`` with only a column of test shot numbers and one row per test shot.

* To send multiple values for one key, write the values separated by commas

  To send multiple values for one key, write the values separated by commas. To include a comma itself in a value, escape it with ``\``. To include ``\`` itself, escape ``\`` with itself and write ``\\``.

* Write the expected values of the request scope in a ``LIST_MAP`` with the ID ``responseResult``

  As with ``requestParams``, write the expected values of the HTTP response (request scope) so that each row corresponds to a test shot. If ``responseResult`` is not prepared, this verification is skipped.

* For HTTP send message, use ``expectedMessageByClient`` and ``responseMessageByClient``

  When the same action uses both sending synchronous message with MOM and HTTP send message, specify the MOM group IDs in ``expectedMessage`` and ``responseMessage``, and the HTTP group IDs in ``expectedMessageByClient`` and ``responseMessageByClient``, separately. The group IDs for sending synchronous message with MOM and for HTTP send message must be set to different values. If the same group ID is specified, the results are not verified correctly.

Write the columns for Nablarch batch applications
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
In addition to the common columns, the following columns can be used.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,60,15

  * - Column name
    - Description
    - Required
  * - ``diConfig``
    - Write the path to the component configuration file used when running the batch
    - Required
  * - ``requestPath``
    - Write the request path used when running the batch
    - Required
  * - ``userId``
    - Write the ID of the user who runs the batch
    - Required
  * - ``setUpTable``
    - The group ID of the data registered in the database before the test
    -
  * - ``setUpFile``
    - The group ID of the data referred to when creating input files
    -
  * - ``expectedTable``
    - The group ID of the expected database state
    -
  * - ``expectedFile``
    - The group ID of the expected output files
    -
  * - ``expectedLog``
    - The ID of the ``LIST_MAP`` that contains the expected log messages
    -
  * - ``expectedMessage``, ``responseMessage``, ``expectedMessageByClient``, ``responseMessageByClient``
    - The group IDs of the expected request message and the response message to return when the test target uses sending synchronous message or HTTP send message. If these are blank and a message is sent, the test fails (if the column itself does not exist, no verification is performed)
    -

.. _testdata_notation-command_line:

Specify command line arguments
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
To specify command line arguments for starting a batch, add columns in the form ``args[n]`` (where the index n is an integer of 0 or greater).

.. important::

  The indexes n must be consecutive integers.

If a column other than ``args[n]`` is added to the test shot list, the column is regarded as a command line option. For example, if the values ``valueA`` and ``valueB`` are written in columns named ``paramA`` and ``paramB``, it is equivalent to specifying the following command line options. All columns except those used by the testing framework (``no``, ``description``, ``expectedStatusCode``, ``setUpFile``, and ``expectedFile``) are passed as options, including ``setUpTable``, ``expectedTable``, ``expectedLog``, ``diConfig``, ``requestPath``, and ``userId``. A column whose value is blank also becomes an option without a value.

.. code-block:: bash

  -paramA=valueA -paramB=valueB

Write the columns for messaging
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
In messaging tests such as receiving synchronous message and receiving asynchronous message, the following columns can be used in addition to the common columns.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,55,20

  * - Column name
    - Description
    - When empty
  * - ``diConfig``
    - Write the path to the component configuration file (required)
    -
  * - ``requestPath``
    - Write the request path used when running the resident process. If the column is not written, ``test`` is used
    -
  * - ``userId``
    - Write the ID of the executing user. If the column is not written, ``test`` is used
    -
  * - ``setUpTable``
    - Collects the ``SETUP_TABLE`` blocks with the same group ID and INSERTs them
    - Skipped
  * - ``expectedTable``
    - Verifies the database with the ``EXPECTED_TABLE`` and ``EXPECTED_COMPLETE_TABLE`` blocks with the same group ID
    - Skipped
  * - ``expectedMessage``
    - Verifies with the request message data blocks with the same group ID
    - Skipped
  * - ``responseMessage``
    - Returns the response message data blocks with the same group ID as the response
    - Skipped
  * - ``expectedLog``
    - The ID of the ``LIST_MAP`` that contains the expected log messages
    - Skipped

In addition to the columns of the test shot list, note the following.

* Write the expected logs in the ``LIST_MAP`` whose ID is written in ``expectedLog``

  Define the expected log messages as a ``LIST_MAP`` with any ID, and write that ID in the ``expectedLog`` column of the test shot list. In the ``LIST_MAP``, write the expected log level in the ``logLevel`` column and a phrase expected to be included in the log in the ``message1`` column. To set multiple phrases, add columns with sequential numbers, such as ``message2``, ``message3``, and so on. These columns are evaluated as AND conditions.

  .. important::

    When an ID is written in ``expectedLog``, write at least one expected log message. If there are zero rows, or if there is no ``LIST_MAP`` with that ID, an exception is thrown because the preparation of the expected values is regarded as insufficient. For test shots that do not verify logs, leave ``expectedLog`` blank.

* For HTTP receive message, ``diConfig``, ``requestPath``, and ``userId`` are required

  When the JSON or XML data format is used, leave ``expectedStatusCode`` blank. The status code is compared as part of the comparison with the message body, because the framework control header is also included in the message body.

Write the columns for entity validation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Entity validation is a separate system that does not use the common columns (``no``, ``description``, and ``expectedStatusCode``), and has the following required columns.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,70

  * - Column name
    - Description
  * - ``title``
    - Description of the test shot
  * - ``expectedMessageId1``
    - The expected validation message ID (if there are several, add ``expectedMessageId2``, ``expectedMessageId3``, and so on with sequential numbers)
  * - ``propertyName1``
    - The name of the property to be validated (as above, columns can be added with sequential numbers)

In addition, write the input parameters in a data block with the reserved ID ``params``. The number of entries in ``params`` must match the number of rows in ``testShots``.

.. _testdata_notation-list_map:

Write LIST_MAP data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
To write a set of general-purpose data in key-value format, use the data type ``LIST_MAP``. When read, the data can be obtained as an object of the Java type ``List<Map<String, String>>``. It is used for various purposes, such as test shot lists, request parameters, expected value objects, and expected logs.

This section covers the notation of ``LIST_MAP`` itself: it describes how to retrieve the data and the rules for resolving IDs, and then shows the notation for the Excel format and the YAML format respectively. Among the data blocks that use this data type, the columns of the test shot list (``testShots``) are described for each processing architecture in :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>` above.

The following methods retrieve data in List or Map format by specifying a data section name and an ID.

- ``TestSupport#getListMap(String sheetName, String id)``
- ``DbAccessTestSupport#getListMap(String sheetName, String id)``

For example, the following table

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 50,50

  * - empNo
    - expected
  * - 00001
    - Taro Yamada
  * - 00002
    - Ichiro Suzuki

is equivalent to the List obtained with the following code.

.. code-block:: java

  List<Map<String, String>> list = new ArrayList<Map<String, String>>();
  Map<String, String> first = new HashMap<String, String>();
  first.put("empNo", "00001");
  first.put("expected", "Taro Yamada");
  list.add(first);
  Map<String, String> second = new HashMap<String, String>();
  second.put("empNo", "00002");
  second.put("expected", "Ichiro Suzuki");
  list.add(second);

The ID of a ``LIST_MAP`` is searched by exact match. If there are multiple data blocks with the same ID in the same data section, only the first one is used, and the second and subsequent ones are ignored. This ID resolution rule is common to uses other than ``testShots``, such as values set in ``ThreadContext`` and log verification data. For example, the same ``LIST_MAP`` format is also used to hold values set in ``ThreadContext`` (``USER_ID``, ``REQUEST_ID``, ``LANG``, etc.) and expected user information (kanji name, kana name, email address, etc.).

For examples, see :ref:`Write LIST_MAP data <testdata_examples-list_map>`.

.. rubric:: For Excel format

In the first row, write ``LIST_MAP=`` followed by an ID that is unique within the sheet. The second row is read as the Map keys, and the third and subsequent rows are read as the Map values.

For examples, see :ref:`Write LIST_MAP data <testdata_examples-list_map>`.

.. rubric:: For YAML format

Write the data in the entry with the specified ID under ``list_maps:``.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "Normal case"
        - no: "2"
          description: "Error case"

For examples, see :ref:`Write LIST_MAP data <testdata_examples-list_map>`.

.. _testdata_notation-table_data:

Write table data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Test data that corresponds to database tables (table data) is written with one of the data types ``SETUP_TABLE``, ``EXPECTED_TABLE``, and ``EXPECTED_COMPLETE_TABLE``. All of them have a common structure: the data type and identifier value, column names, and data rows. ``LIST_MAP`` shares this structure, but it does not correspond to a database table; it is general-purpose data held in memory as a Java ``List<Map<String, String>>`` (for details, see :ref:`Write LIST_MAP data <testdata_notation-list_map>`). This section describes points to note when writing preparation data, how to consolidate preparation data common to an entire test class, points to note when writing expected values, omitting columns, and writing zero-row data. The notation that differs by format is then shown separately for the Excel format and the YAML format.

There are restrictions on the types of the columns that can be written in test data. Only columns of types supported by :java:extdoc:`SqlPStatement <nablarch.core.db.statement.SqlPStatement>` can be written as test data. Columns of other types (for example, Oracle ROWID and PostgreSQL OID) cannot be written.

For examples, see :ref:`Write table data <testdata_examples-table_data>`.

Write preparation data (SETUP_TABLE)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
When writing preparation data (``SETUP_TABLE``), note the following.

- Primary key columns cannot be omitted. If omitted, a default value according to the type (``0`` for numeric types, a half-width space for character types, etc.) is INSERTed as is
- Likewise, numeric columns with an FK cannot be omitted. If omitted, the value ``0`` is INSERTed, and if the referenced table has no row with ID=0, an error occurs due to an FK violation. For a column that should be NULL, explicitly specify ``null`` instead of omitting it. Omitting a column is not equivalent to specifying NULL
- Registration with ``SETUP_TABLE`` works by first DELETEing all rows of the target table and then INSERTing the data again. Because the testing framework does not clean up after a test ends, the DELETE of a parent table may fail due to an FK violation caused by child table rows left by another test. When preparing a parent table that has an FK relationship, also include the child tables as targets of ``SETUP_TABLE``. Rows are deleted in order from the child tables to the parent table

.. _testdata_notation-setupdb:

Consolidate common preparation data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Write preparation data common to an entire test class together in a data section named ``setUpDb``. The ``SETUP_TABLE`` blocks written here are inserted once per call of the method that runs the test (``execute``), before the first test shot is executed. When ``execute`` is called multiple times from one test method, the data is inserted again each time. For Nablarch batch applications and messaging, you can also insert the data again for each test shot by specifying ``true`` as the second argument of the method that runs the test. Multiple ``SETUP_TABLE`` blocks can be written in one data section, and at run time all the ``SETUP_TABLE`` blocks in that data section are registered.

For preparation data that differs for each test shot, write ``SETUP_TABLE`` in the data section of the test method instead of ``setUpDb``, and specify its group ID in the ``setUpTable`` column of the test shot list (see :ref:`Selecting data by group ID <testdata_notation-group_id>`). This data is inserted for each test shot after ``setUpDb`` is inserted. Because ``SETUP_TABLE`` DELETEs all rows of the target table before INSERTing, if the same table is written in both places, that table contains only the preparation data of the test shot.

Write expected values (EXPECTED_TABLE, etc.)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
When writing expected values (``EXPECTED_TABLE``), note the following.

- If a column is omitted, that column is excluded from comparison. Write only the columns you want to verify
- Rows on the expected side and rows on the database side are matched by primary key values. For this reason, the primary key columns are the only columns that cannot be omitted, even on the expected side
- Every row that exists on the database side must be written on the expected side. It is not possible to verify only some rows of a table; if the database contains a row that is not written on the expected side, an error indicating an extra row occurs

.. important::

  When primary key values are determined by automatic numbering (IDENTITY, sequences, etc.), the values issued during test execution are not fixed, so primary key values cannot be written on the expected side. For numbering with sequence objects, you can make the values at test execution known in advance by replacing it with table numbering in the component configuration file for testing (see :ref:`Fixing the System Date and Time and Generated IDs <fixed_time_and_id>`). When numbering is performed on the database side and cannot be replaced, as with IDENTITY columns, the table cannot be verified with ``EXPECTED_TABLE`` or ``EXPECTED_COMPLETE_TABLE``. SELECT the columns other than the primary key in the test code, and compare the result with expected values in a :ref:`LIST_MAP <testdata_notation-list_map>` using ``assertSqlResultSetEquals`` (see :ref:`Component Unit Test (Action Class and Component Class) <component_unit_test>` and :ref:`Request Unit Test (Web Application) <request_unit_test_web>`).

You do not need to be aware of the order of records at comparison time, because records are compared by matching primary keys. Multiple ``EXPECTED_TABLE`` blocks can be written in one data section, and all of them are compared at run time. The format of expected values for columns of type ``java.sql.Timestamp`` is ``"yyyy-mm-dd hh:mm:ss.fffffffff"`` (f is 9 digits of nanoseconds). Even when nanoseconds are not set, the value is displayed as 0 nanoseconds, so a decimal point and zero must be appended to the expected value (example: ``2010-01-01 12:34:56.0``).

.. _testdata_notation-column_omission:

Omit columns
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
When writing preparation data and expected values for the database, columns that are irrelevant to the test can be omitted. Omitted columns are treated as having default values set by the testing framework. This improves the readability of test data, and even when a table definition changes, the test data does not need to be modified as long as the changed columns are irrelevant. This function is particularly effective in update tests in which only some of many columns are updated.

The range that can be omitted and the handling of omitted columns differ by data type.

* Preparation data (``SETUP_TABLE``)

  Columns other than the primary key can be omitted. The default values in the following table are INSERTed as is into omitted columns.

* ``EXPECTED_TABLE``

  As described above, omitted columns are excluded from comparison.

* ``EXPECTED_COMPLETE_TABLE``

  The comparison is performed as if omitted columns contain the default values in the following table. In update tests where you also want to confirm that irrelevant columns have not been updated, use ``EXPECTED_COMPLETE_TABLE`` instead of ``EXPECTED_TABLE``.

* Comparison of search results with ``LIST_MAP`` (``expectedSearch``, etc.)

  Columns cannot be omitted. Because the ``LIST_MAP`` comparison is an exact match of the entire Map and does not support omitting individual columns, all the searched columns must be written. Partial checks, such as checking only the primary key, are not possible.

.. important::

  In insert tests, even if columns can be omitted functionally, it is recommended to write all columns of newly registered records. If only some columns are checked, it is not possible to detect cases in which the process under test writes values that it should not write.

The default values used when columns are omitted are as follows (these are the values used when not explicitly specified in the component configuration file, and can be customized with the ``BasicDefaultValues`` class. For how to customize them, see :ref:`Change the default values of omitted table columns <testdata_setting-column_default_values>`).

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,60

  * - Column type
    - Default value
  * - Numeric type
    - ``0``
  * - Fixed-length string type (CHAR, NCHAR)
    - Half-width spaces × column length
  * - Variable-length string type (VARCHAR, etc.)
    - ``" "`` (one half-width space)
  * - Date type
    - The epoch (depends on the JVM time zone setting; ``"1970-01-01 09:00:00.0"`` in a JST environment)
  * - Binary type
    - HexString representing 10 zero bytes
  * - Boolean type
    - ``"false"``

.. important::

  Note that the default value of a ``DATE`` column depends on the time zone setting of the JVM that runs the test, and gives different results in a JST environment and a UTC environment.

For example, suppose you want to confirm that "the deletion flag of records past their expiration date is updated to ``1``", and the table has columns that are irrelevant to the function under test (``COL_A`` to ``COL_D``). Writing all columns lowers readability and requires irrelevant modifications when the table definition changes. By narrowing the columns down to the relevant ones (primary key, expiration date, and deletion flag) and changing the data type of the expected values from ``EXPECTED_TABLE`` to ``EXPECTED_COMPLETE_TABLE``, the comparison is performed as if the omitted columns contain default values, so you can verify whether irrelevant columns have changed as well.

Write zero-row data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Table data can be made zero rows by writing no data rows at all.

When preparation data has zero rows, only the DELETE of all rows performed in registration with ``SETUP_TABLE`` is carried out, and the target table becomes empty. To start a test from a state with no records, write zero-row preparation data.

When expected values have zero rows, the test verifies that the table has no records. Use this to confirm that the target table becomes empty as a result of the process.

The handling of column names differs by format. In the Excel format, the row of column names is required, and this row contains column names or a marker column. In the YAML format, column names are not needed, and an empty array ``[]`` is written in ``rows:``.

For examples, see :ref:`Write table data with zero rows <testdata_examples-empty_table>`.

.. rubric:: For Excel format

After the identifier row, write the row of column names and the data rows.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - SETUP_TABLE=TABLE_NAME
    -
    -
  * - COLUMN_1
    - COLUMN_2
    - COLUMN_3
  * - value 1
    - value 2
    - value 3

Write null values and empty strings as follows.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,70

  * - Value
    - How to write
  * - null (Java null)
    - ``null`` in the cell (case insensitive)
  * - Empty string
    - Leave the cell empty
  * - Empty string in a date type column
    - Leave the cell empty (treated as null)

In the row of column names (the second row), trailing empty cells are treated as if the row ended before them. The following row of column names gives the same result as writing only the two columns ``ID`` and ``NAME``.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 34,33,33

  * - ID
    - NAME
    -
  * - 1
    - Yamada
    -

By the same mechanism, when a data row (the third and subsequent rows) has fewer cells than the row of column names, the columns that were not written are treated as if empty strings were set.

Write zero-row data as follows. The same applies to both preparation data and expected values.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - SETUP_TABLE=TABLE_NAME
    -
    -
  * - COLUMN_1
    - COLUMN_2
    - COLUMN_3

Even when no data rows are written, the row of column names cannot be omitted. Because the row following the identifier row is read as the row of column names, if the row of column names is not written, the next row that appears becomes the row of column names. When writing no column names at all, place only one marker column in this row. Because marker columns are excluded from reading, this results in zero-row table data without column names (see :ref:`Handle comments, marker columns, and empty entries <testdata_notation-comment_and_marker>`).

For examples, see :ref:`Write table data <testdata_examples-table_data>`.

.. rubric:: For YAML format

Write each row as an object in the ``rows:`` array.

.. code-block:: yaml

  setup_tables:
    - table: TABLE_NAME
      rows:
        - COLUMN_1: "value 1"
          COLUMN_2: "value 2"
          COLUMN_3: "value 3"

* The ``table`` key is required

  Write it in each entry of ``setup_tables``, ``expected_tables``, and ``expected_complete_tables``.

* Column names are determined by the keys of the first row (the first element of ``rows:``)

  If a subsequent row does not have some of these keys, those columns are treated the same as if ``null`` were explicitly specified. If a subsequent row adds a key that is not in the first row, that key is not read.

Write null values and empty strings as follows.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,70

  * - Value
    - How to write
  * - null (Java null)
    - Lowercase ``null`` without quotes (``NULL``, ``Null``, and ``~`` become strings)
  * - Empty string
    - ``""``
  * - Empty string in a date type column
    - ``""`` (treated as null)

For zero-row data, write an empty array ``[]`` in ``rows:``. The same applies to both preparation data and expected values.

.. code-block:: yaml

  setup_tables:
    - table: TABLE_NAME
      rows: []

For examples, see :ref:`Write table data <testdata_examples-table_data>`.

.. _testdata_notation-file_data:

Write file data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Test data that corresponds to fixed-length files and variable-length files (file data) is written with one of the data types ``SETUP_FIXED`` and ``EXPECTED_FIXED`` (fixed-length), or ``SETUP_VARIABLE`` and ``EXPECTED_VARIABLE`` (variable-length). This section describes the order in which the elements are written, the role of each element, the constraints common to both formats, directives, and field data types. The notation is described below for the Excel format and the YAML format respectively. Write a file data block in the following order.

.. code-block:: text

  Directives (0 or more)
    → Record type + field names
      → Field data types (type of each field)
        → Field lengths (fixed-length only)
          → Data (0 or more)

The name and role of each element are as follows.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,70

  * - Term
    - Definition
  * - Record type
    - Indicates the record type of the file data
  * - Field name
    - The name of each field
  * - Field data type
    - The field data type of each field (example of the Japanese notation: ``半角英字``)
  * - Field length
    - The byte length of each field (exists only for fixed-length files)
  * - Data
    - The actual data (a sequence of values for one record)
  * - Padding
    - The process that automatically fills in data according to the field data type when the byte length of the data is shorter than the field length

The following rules apply to file data.

* File data for preparation and for expected values is collected without distinguishing fixed-length from variable-length

  File data for preparation (``SETUP_FIXED`` and ``SETUP_VARIABLE``) is collected together without distinguishing fixed-length from variable-length. The same applies to expected value files (``EXPECTED_FIXED`` and ``EXPECTED_VARIABLE``). Whether a file is fixed-length or variable-length is determined by the description in the data block.

* Write expected values in the same notation as preparation data

  Write the expected file contents in the same notation as preparation data, changing only the data type to ``EXPECTED_FIXED`` or ``EXPECTED_VARIABLE``. As with search results and database states, link them to the test shot list by group ID. The way file data is written is the same for both resident batches and on-demand batches.

* If no data rows are written, the result is a file with zero rows that has only record definitions

  A block in which only the record definitions (record type, field names, field data types, and field lengths) are written and no data rows are written represents a file with zero rows of content in that record layout. For preparation data, a 0-byte file is placed, and for expected values, the test verifies that the output file has zero rows. Because it has record definitions, it is distinguished from the "0-byte empty file" described next.

* A 0-byte empty file is represented by a file data block without record definitions

  A 0-byte empty file is expressed as a file data block that has no record definitions.

* Values of trailing fields can be omitted

  It is not necessary to write as many values as there are fields. If the values of trailing fields are not written, those fields are treated as ``""``. Using this, if you write a row in which all fields are omitted (in the Excel format, a row in which ``""`` is written in any one field; in the YAML format, a row in which all values in ``rows:`` are ``""``), it is held as a record in which all fields are ``""``. For a fixed-length file, it is written out as a fixed-length record in which each field is padded according to its field data type.

  .. important::

    Note the following two points about the handling of empty cells in data rows.

    - In the Excel format, a row in which all cells are empty is skipped entirely, as with blank rows in table data, and does not become a record. To make a record in which all fields are ``""``, write ``""`` in any one field
    - If ``null`` is written in a trailing field, it becomes ``""`` regardless of the format. However, if any field after that ``null`` has a value that is neither an empty string nor null, the ``null`` is kept as null (``""`` and ``null`` values that line up at the end of the row all become ``""``)

* Padding is performed automatically according to the field data type

  When the byte length of the data is shorter than the specified field length, padding is performed according to the field data type of that field. The padding algorithm is the same as in the Nablarch Application Framework itself.

* Write binary data in hexadecimal format

  For example, ``0x1AB`` is interpreted as a 2-byte byte array, ``0000 0001 1010 1011`` (``0x01AB``). If the prefix ``0x`` is not added to the test data, the data is regarded as a string, encoded with the character encoding of the directive, and converted to a byte array. For example, in a file whose character encoding is Windows-31J, writing ``1AB`` in a binary type field converts it to a 3-byte byte array.

A directive specifies an attribute of the file or message format and is written with two elements: a key name and a value (at least two elements are required). Default values can also be specified together in map format in the component configuration file. In the **Excel format**, write directives at the beginning of the file data block (before the record definitions) in the form ``| key name | value |``. In the **YAML format**, write them in the ``directives:`` object in ``key: value`` format.

The directive keys valid for fixed-length files are limited to the following 11.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,60

  * - Directive key
    - Description
  * - ``file-type``
    - Set automatically (``"Fixed"``). Usually does not need to be written
  * - ``text-encoding``
    - Character encoding of the file
  * - ``record-length``
    - Calculated automatically from the total of the field lengths. Usually does not need to be written
  * - ``record-separator``
    - Record separator. Specify line break codes with the symbols ``NONE`` / ``CR`` / ``LF`` / ``CRLF``. If something other than a symbol is written, that string itself becomes the separator
  * - ``positive-zone-sign-nibble``, ``negative-zone-sign-nibble``
    - Positive and negative sign nibbles for zoned decimal
  * - ``positive-pack-sign-nibble``, ``negative-pack-sign-nibble``
    - Positive and negative sign nibbles for packed decimal
  * - ``required-decimal-point``
    - Whether a decimal point is required (``true`` / ``false``)
  * - ``fixed-sign-position``
    - Whether the sign is placed at a fixed position (``true`` / ``false``)
  * - ``required-plus-sign``
    - Whether a plus sign is output (``true`` / ``false``)

The directive keys valid for variable-length files are limited to the following 9.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,60

  * - Directive key
    - Description
  * - ``file-type``
    - Set automatically (``"Variable"``). Usually does not need to be written
  * - ``text-encoding``
    - Character encoding of the file
  * - ``record-separator``
    - Record separator. Specify line break codes with the symbols ``NONE`` / ``CR`` / ``LF`` / ``CRLF``. If something other than a symbol is written, that string itself becomes the separator
  * - ``field-separator``
    - Field separator. The default is ``","``. The value must be one character; the only exception is ``\t``, a two-character notation that represents a tab. Any other value causes an error
  * - ``quoting-delimiter``
    - Quote character
  * - ``ignore-blank-lines``
    - Whether to ignore blank lines
  * - ``requires-title``
    - Whether there is a title row
  * - ``max-record-length``
    - Maximum record length
  * - ``title-record-type-name``
    - Record type name of the title record

Specify the field data type of a field with the following Japanese type names.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 45,15,40

  * - Japanese type name
    - Type symbol
    - Purpose
  * - ``半角英字`` / ``半角数字`` / ``半角記号`` / ``半角カナ`` / ``半角英数字`` / ``半角英数字記号`` / ``半角``
    - ``X``
    - Half-width characters
  * - ``全角英字`` / ``全角数字`` / ``全角ひらがな`` / ``全角カタカナ`` / ``全角漢字`` / ``全角``
    - ``N``
    - Full-width characters
  * - ``全半角``
    - ``XN``
    - Mixed full-width and half-width
  * - ``数値`` / ``符号無ゾーン10進数``
    - ``Z``
    - Zoned decimal (unsigned)
  * - ``符号付ゾーン10進数``
    - ``SZ``
    - Zoned decimal (signed)
  * - ``符号無パック10進数``
    - ``P``
    - Packed decimal (unsigned)
  * - ``符号付パック10進数``
    - ``SP``
    - Packed decimal (signed)
  * - ``符号無数値``
    - ``X9``
    - Number in binary representation (unsigned)
  * - ``符号付数値``
    - ``SX9``
    - Number in binary representation (signed)
  * - ``バイナリ``
    - ``B``
    - Binary data

The following rules apply to writing numeric fields.

* For the ``X9`` and ``SX9`` types (numbers in binary representation), write the actual byte sequence representation as is

  Write the actual value in the fixed-length format, including padding characters and the sign. For example, with a format definition in which the field length is 10 digits, the padding character is ``0``, ``required-decimal-point`` and ``fixed-sign-position`` are ``true``, and ``required-plus-sign`` is ``false``, write ``12345`` as ``0000012345`` and ``-12.34`` as ``-000012.34``.

* Field data types dedicated to testing can be registered

  If a field data type named ``TEST_{type symbol}`` is registered in the component configuration file, that type is used instead of the original type. For how to register it, see :ref:`Register field data types for testing unsigned and signed numbers <testdata_setting-test_data_types>`.

For examples, see :ref:`Write file data <testdata_examples-file_data>`.

.. rubric:: For Excel format

* Place directive rows after the identifier row, followed by the record type and subsequent rows

  The order in which the rows are written and the contents of each row are as follows.

  .. list-table::
    :class: white-space-normal
    :header-rows: 0
    :widths: 25,25,25,25

    * - SETUP_FIXED[group ID]=file path
      -
      -
      -
    * - directive name
      - setting value
      -
      -
    * - record type
      - field name (1)
      - field name (2)
      - ...
    * -
      - field data type (1)
      - field data type (2)
      - ...
    * -
      - field length (1)
      - field length (2)
      - ...
    * -
      - data (1-1)
      - data (2-1)
      - ...
    * -
      - data (1-2)
      - data (2-2)
      - ...

  .. list-table::
    :class: white-space-normal
    :header-rows: 1
    :widths: 25,75

    * - Name
      - Description
    * - Group ID
      - Links the block to the group ID written in ``setUpFile`` or another column of the test shot list
    * - File path
      - Write the file path (including the file name) relative to the current directory
    * - Directive row
      - Write directives. Write the setting value in the cell to the right of the directive name cell (multiple rows can be specified)
    * - Record type
      - Write the record type. For multiple record layouts, write these rows consecutively
    * - Field name
      - Write as many as there are fields
    * - Field data type
      - Write the field data type of each field with a Japanese name, such as ``半角英字``
    * - Field length
      - Write as many as there are fields. If ``"-"`` is specified, the length is automatically expanded to the maximum byte length among all added records. In this case, line breaks contained in the values, and the whitespace before and after them, are removed
    * - Data
      - If there are multiple records, continue writing them on the following rows

* Always leave the first cell of each data row empty

  As a constraint specific to the Excel format, always leave the first cell of each data row empty (null or an empty string).

* Do not duplicate field names within one record type

  For example, there must not be two or more fields named "Name". In such cases, usually give unique names such as "Primary member name" and "Family member name". The same name may exist in different record types. For example, the header record and the trailer record may each have a field named "Count".

* For variable-length files, do not write the field length row

  Preparing a variable-length file is almost the same as for a fixed-length file. The only difference from a fixed-length file is that the field length row is not written for a variable-length file. To change the field separator, specify the ``field-separator`` directive explicitly. For example, to use a tab as the separator, specify ``field-separator=\t``.

* Write multiple record layouts consecutively

  When multiple record layouts are written consecutively in one file data block, a new record layout begins at the point where a new record type and field names are written after the data. For example, a membership data file (character encoding ``Windows-31J``, record separator ``CRLF``) consisting of one header record, two data records, one trailer record, and one end record is written with the following four record layouts in succession.

  .. list-table::
    :class: white-space-normal
    :header-rows: 1
    :widths: 20,25,25,30

    * - Record type
      - Field 1
      - Field 2
      - Field 3
    * - Header
      - Record classification (半角数字, 1 digit): ``0``
      - FILLER (半角, 10 characters)
      -
    * - Data
      - Record classification (半角数字, 1 digit): ``1``
      - Membership number (半角数字, 10 digits): ``0000000001``
      - Join date (半角数字, 8 digits): ``20100101``
    * - Trailer
      - Record classification (半角数字, 1 digit): ``8``
      - Record count (数値, 5 digits): ``2``
      - FILLER (半角, 4 characters)
    * - End
      - Record classification (半角数字, 1 digit): ``9``
      - FILLER (半角, 10 characters)
      -

* For a 0-byte empty file, write only the directives and omit the record definitions

  .. code-block:: text

    SETUP_VARIABLE=work/members.csv

    text-encoding    Windows-31J
    record-separator CRLF
    // Empty file

For examples, see :ref:`Write file data <testdata_examples-file_data>`.

.. rubric:: For YAML format

Write as follows.

.. code-block:: yaml

  setup_files:
    - path: work/input.txt
      type: fixed
      directives:
        text-encoding: MS932
      records:
        - record_type: DATA
          fields:
            - {name: USER_ID, type: 半角, length: 10}
            - {name: AMOUNT,  type: 数値, length: 10}
          rows:
            - ["001", "5000"]

- Each element of ``fields:`` has the form ``{name: field name, type: field data type, length: byte length}``
- Write ``type`` with the same Japanese type names as in Excel. The conversion tool also outputs the Excel type names as is
- ``length`` is valid as either an integer (``length: 10``) or a string (``length: "10"``), and YAML generated by the conversion tool uses the string form
- Each row of ``rows:`` is in array form, with values listed in the same order as ``fields:``, one value per field. The Excel format constraint that the first cell must be empty does not apply
- Enclose the values in ``rows:`` in double quotes
- The three keys ``path``, ``type``, and ``records`` are required
- Values of ``directives:`` may be written as integers or boolean values, as in ``record-length: 10``, or as strings enclosed in double quotes, as in ``record-length: "10"``. YAML generated by the conversion tool uses the string form
- For a record layout with zero data rows, write an empty array ``[]`` in ``rows:``
- For a 0-byte empty file, write an empty array ``[]`` in ``records:``. This has a different meaning from ``rows: []`` (record definitions exist but there are no data rows)

For examples, see :ref:`Write file data <testdata_examples-file_data>`.

.. _testdata_notation-messaging_data:

Write messaging data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In test data for messaging (messaging with MOM, HTTP messaging, etc.), request messages and response messages are written as data blocks, one data block per message. Message data blocks are used in the following three ways depending on the type of test.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,35,40

  * - Test
    - Data type and identifier
    - Where to write
  * - Tests of message receiving (request unit test)
    - Write the request message in ``MESSAGE=setUpMessages`` and the expected values of the response message in ``MESSAGE=expectedMessages``. The identifier values are fixed
    - Data section of the test class
  * - Tests of sending synchronous message (request unit test)
    - The four data types described below. The identifier value is the request ID, and group IDs are added to select the data
    - Data section of the test class
  * - Tests of sending synchronous message (mockup class for subfunction unit tests)
    - The same four data types. The identifier value is the request ID, and there is no group ID
    - Under the base directory set in the ``sendSyncTestData`` key of the component configuration file. In the Excel format, the ``message`` sheet of the file with the same name as the request ID; in the YAML format, ``message.yaml`` under the directory with the same name as the request ID (``message`` is a fixed name)

For receiving asynchronous message, there is no response message, so ``expectedMessages`` does not need to be written. Only the expected state of the database is checked.

This section describes the structure of message data blocks, messages for sending synchronous message, messages for the mockup class for subfunction unit tests, and error case tests, in that order. The notation that differs between the Excel format and the YAML format is shown separately at the end.

For examples, see :ref:`Write messaging data <testdata_examples-messaging_data>`.

Compose a message data block
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
A message data block consists of the following three parts.

* Directives

  Write values common to the entire message as key-value pairs. ``file-type`` and ``record-length`` do not need to be written. This is because the testing framework supports only fixed-length messages, and the record length is calculated automatically from the field lengths.

* Framework control header

  Write values common to the entire message as key-value pairs. The field names differ for each project and are determined by the ``reader.fwHeaderfields`` key of ``SystemRepository`` (example: ``reader.fwHeaderfields=requestId,addHeader``). The defaults are the four fields ``requestId``, ``userId``, ``resendFlag``, and ``resultCode``. To interpret the framework control header, an implementation class of ``FwHeaderDefinition`` must be registered as a component with the name ``fwHeaderDefinition``. If it is registered with a different name, override the ``getFwHeaderDefinitionName()`` method.

* Message body

  Has the same structure as the file data described above: field names, field data types, field lengths, and data.

The following rules apply to the message body.

* There is one record layout

  Unlike file data, it does not have multiple record layouts.

* Field names cannot be duplicated

  For example, there must not be two or more fields named "Name".

* Values of trailing fields can be omitted

  It is not necessary to write as many values as there are field names. If the values of trailing fields are not written, those fields are treated as ``""``. The handling when ``null`` is written at the end is also the same as for file data.

* Multiple messages are matched in the order in which they are written

  Messages are matched with the messages actually sent and received in the order in which they are written, not by the values of the sequential numbers.

* Padding and binary data are handled in the same way as file data

  The same applies to messages for receiving synchronous message (resident process).

* The handling of the record type differs by data type

  For ``MESSAGE`` (``setUpMessages`` and ``expectedMessages``), the written value is not used, and the default record type (``"default"``) is used. For the four data types used for sending synchronous message and for the messages of the mockup class for subfunction unit tests, the written value becomes the record type as is.

Write messages for sending synchronous message
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Write the expected values of request messages and the response messages with the following four data types.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,20,40

  * - Data type
    - Setting value
    - Purpose
  * - ``EXPECTED_REQUEST_HEADER_MESSAGES``
    - Request ID
    - Expected values of the request message header
  * - ``EXPECTED_REQUEST_BODY_MESSAGES``
    - Request ID
    - Expected values of the request message body
  * - ``RESPONSE_HEADER_MESSAGES``
    - Request ID
    - Response message header data
  * - ``RESPONSE_BODY_MESSAGES``
    - Request ID
    - Response message body data

The following rules apply.

* Match the number of headers and bodies

  The total numbers of data rows of ``EXPECTED_REQUEST_HEADER_MESSAGES`` and ``EXPECTED_REQUEST_BODY_MESSAGES`` must match. When a message is sent N times with one request ID, write N headers and N bodies.

* An expected request message with no data rows verifies that no message is sent

  If only the field name row is written in ``EXPECTED_REQUEST_HEADER_MESSAGES`` and ``EXPECTED_REQUEST_BODY_MESSAGES`` and no data rows are written, the number of expected messages is zero, and the test verifies that not a single message is sent with that request ID. In subfunction unit tests, this record layout is used to output the request messages actually sent to the log.

* Write messages consecutively in the order in which they are sent

  The order in which they are written corresponds to the sending order. In the Excel format, also make the values of the sequential numbers follow that order. When there are multiple request IDs to send, the sending order cannot be tested.

* For a message with multiple records, alternate headers and bodies

  When a request message has multiple records, you may be tempted to write multiple pieces of business data under one header without duplicating the header, but headers and records must alternate. If the header is not defined repeatedly, the number of business data records and the number of headers do not match, and an assertion error occurs.

* Write messages with the same request ID together and make their lengths the same

  When a message is sent multiple times, write the data with the same data type and the same request ID together, and make the message lengths the same. For the response message body of HTTP send message (``RESPONSE_BODY_MESSAGES``), the string length of each data entry must be the same. Tests whose contents cannot have the same length must be performed manually.

* Multiple message pools with the same group ID use the identifier value as the request ID

  When multiple message pools with the same group ID are collected, the identifier value is used as the request ID.

* If there is no status code column, the default value ``"200"`` is used

  This applies to both Excel and YAML.

* The names of format definition files are determined by the request ID

  They follow the rule ``{requestId}_RECEIVE`` for response messages and ``{requestId}_SEND`` for request messages.

* A long message body can be split into multiple fields

  When a string is so long that writing it in one field would reduce readability, message bodies such as ``RESPONSE_BODY_MESSAGES`` and ``EXPECTED_REQUEST_BODY_MESSAGES`` can be split into multiple fields. Any strings can be used as the field names when splitting.

* The header format is generally common to request messages and response messages

  In sending synchronous message with MOM, a common format is generally used for the header parts of request messages and response messages. For the body parts, different formats can be defined for request messages and response messages.

The assertion method for response messages is switched by the value of the ``file-type`` directive or by the setting of the ``messaging.assertAsMapFileType`` key of ``SystemRepository``. When not set, the default is the ``"Fixed"`` format (field-by-field assertion).

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,60

  * - Value of ``file-type``
    - Assertion method
  * - ``Fixed`` or not specified
    - The message is split into the fields written in the test data and asserted field by field
  * - Other values
    - The entire message is treated as a string and asserted

When using the JSON or XML data format, the following three points are required.

* Write only one test shot per data section

  This is due to the constraint of the testing framework that, for the message body, the string length of each row is expected to be the same. With the JSON and XML formats, in which the length of request messages generally differs for each request, effectively only one test shot can be written.

* Specify ``"-"`` as the field length of the message body

  With JSON and XML, the message length differs for each message, so the field length cannot be fixed. If ``"-"`` is specified, the message length is determined according to the contents of the test data.

* Always set ``file-type`` and assert the entire message as a string

  Because the actual message is read according to the message length in the test data, it may not be read correctly if the message length in the test data differs from that of the actual message.

Write messages for the mockup class for subfunction unit tests
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The messages read by the mockup class for subfunction unit tests differ from those for request unit tests in the following points.

* Define the message formats and data together in a data section with the fixed name ``message``

  As described above, the location is under the base directory set in the ``sendSyncTestData`` key. ``sendSyncTestData`` is not the identifier of a data block. In request unit tests, the test data for sending synchronous message is written in a data section in the data container of the test class, so ``sendSyncTestData`` is not used.

* Identifiers do not have group IDs

  Write them as in ``EXPECTED_REQUEST_HEADER_MESSAGES=request ID``.

* Write data only for response messages

  For request messages, in messaging with MOM, define only the format used for log output. The mockup class for HTTP send message does not read request message data blocks and uses the format definition file for log output, so request messages do not need to be written.

* Error case tests can also be performed with the ``errorMode:`` notation described below

Write error case tests
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Setting a specific value that starts with ``errorMode:`` in the first field of a response message enables error case tests. Write the value in both the header and the body of the response message.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,40,30

  * - Setting value
    - Failure
    - Behavior
  * - ``errorMode:timeout``
    - Test in which a timeout error occurs during message sending
    - Throws an exception according to the processing architecture (``MessageSendSyncTimeoutException`` for sending synchronous message with MOM, and ``HttpMessagingTimeoutException`` for HTTP send message; both are subclasses of ``MessagingException``). However, the mockup class used in subfunction unit tests of sending synchronous message with MOM does not throw an exception, and returns null as the return value of the ``sendSync`` method
  * - ``errorMode:msgException``
    - Test in which a message sending/receiving error occurs
    - Throws ``MessagingException``

.. important::

  ``errorMode:`` can be written in data blocks of response messages (the RESPONSE types), and it takes effect both in the path that returns response messages in request unit tests and in sending and receiving via the mockup class in subfunction unit tests. The expected values of request messages (``EXPECTED_REQUEST_HEADER_MESSAGES`` and ``EXPECTED_REQUEST_BODY_MESSAGES``) do not trigger failures.

.. tip::

  If ``MessagingException`` is not explicitly handled in the business action, there is no need to perform error case tests in individual request unit tests.

.. rubric:: For Excel format

* Identifier row

  Write ``data type=identifier value``, as in ``MESSAGE=setUpMessages`` and ``MESSAGE=expectedMessages``. An example of the format with a group ID is ``EXPECTED_REQUEST_BODY_MESSAGES[group ID]=request ID``. The messages for the mockup class for subfunction unit tests are defined together in one Excel file with the fixed sheet name ``message``, and the identifiers are written without group IDs, as in ``EXPECTED_REQUEST_HEADER_MESSAGES=request ID``.

* Framework control header

  Write it before the field name row (the row with ``no`` written in the first cell) in the form ``| field name | value |`` (the same "name and value" form as directives). Among the name-value rows, a row whose name is neither a directive name nor in ``reader.fwHeaderfields`` is read as the field name row instead of the framework control header.

* Label column

  The first cell of each row of the message body is a label column that is not read as a field. By convention, write ``no`` in the first cell of the field name row, and write the sequential number of the message in the first cell of each data row. The value for an error case test with ``errorMode:`` is also written in the cell next to this label column (the first field excluding ``no``).

* Record type

  Whether the first cell of the field name row is treated as the record type depends on the data type, as described above. For a data type in which the written value becomes the record type as is, if ``no`` is written according to the convention, the record type also becomes ``no``.

For examples, see :ref:`Write messaging data <testdata_examples-messaging_data>`.

.. rubric:: For YAML format

.. code-block:: yaml

  messages:
    - id: setUpMessages
      directives:
        text-encoding: Windows-31J
      fw_header:
        requestId: hoge
        userId: moge
      records:
        - record_type: default
          fields:
            - {name: User name, type: 全角, length: 50}
            - {name: Remarks,   type: 全角, length: 200}
          rows:
            - ["電文太郎", "特筆なし"]

* Directives and the framework control header

  ``directives:`` (``text-encoding``, etc.) and ``fw_header:`` (``requestId``, etc.) are separate keys. In the Excel format, both are "name and value" rows, but in the YAML format, the framework control header is separated into its own key.

* Keys that can be written in ``fw_header:``

  Only the names in ``reader.fwHeaderfields`` (``requestId``, ``userId``, ``resendFlag``, and ``resultCode`` when omitted). Any other key causes an error. As in the Excel format, the names treated as the framework control header are determined by ``reader.fwHeaderfields``.

* Data types that use ``fw_header:``

  Used only in ``messages`` (``MESSAGE``). It is not used in the four types ``EXPECTED_REQUEST_HEADER_MESSAGES``, ``EXPECTED_REQUEST_BODY_MESSAGES``, ``RESPONSE_HEADER_MESSAGES``, and ``RESPONSE_BODY_MESSAGES``; in these, header fields such as ``requestId`` are also written field by field in ``fields:`` and ``rows:`` of ``records``. This is due to the difference in testing approach: specifying values versus verifying and generating data field by field.

* Each row of ``rows:``

  Unlike the Excel format, no leading label column is placed; only the values are listed, in the same order as ``fields:``, one value per field. The sequential numbers of messages used for sending synchronous message are assigned automatically, starting from 1, in the order in which the rows are written in ``rows:``, so they are not written in the test data. For an expected request message without data rows, write an empty array ``[]`` in ``rows:``.

* Values of ``fw_header:``

  They are read as strings. A value consisting only of digits (such as ``requestId: 1234567890``) is converted to a number if not quoted, causing a schema validation error for the entire file, so enclose it in double quotes. As in the Excel format, :ref:`special notation <testdata_notation-special_notation>` can be used in the values.

* Record layout of ``records:``

  Write only one. Writing two or more causes an error.

For examples, see :ref:`Write messaging data <testdata_examples-messaging_data>`.

.. _testdata_notation-special_notation:

Write special values such as null, empty strings, and line breaks
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In values of test data, you can use not only the actual values themselves but also notations with special meanings (special notation). Only values that match special notation are converted, and other values are used as is. There are four special notations.

* ``${systemTime}``, ``${updateTime}``, and ``${setUpTime}`` (system date and time)

  ``${systemTime}`` is converted to the system date and time. The system date and time is a Timestamp obtained from the SystemTimeProvider implementation class configured in the component configuration file, in the format ``2011-04-11 01:23:45.0``. ``${updateTime}`` is an alias of ``${systemTime}`` and is used especially as the expected value when a database timestamp is updated. ``${setUpTime}`` is a fixed value written in the component configuration file, used when you want to use a predetermined value for timestamps during database setup.

* ``${character type,number of characters}`` (a string of the specified character type and number of characters)

  The available character types are limited to the following 14.

  .. list-table::
    :class: white-space-normal
    :header-rows: 1
    :widths: 100

    * - Available character types
    * - Half-width alphabetic characters (半角英字) / Half-width digits (半角数字) / Half-width symbols (半角記号) / Half-width katakana (半角カナ) / Full-width alphabetic characters (全角英字) / Full-width digits (全角数字) / Full-width hiragana (全角ひらがな) / Full-width katakana (全角カタカナ) / Full-width kanji (全角漢字) / Full-width symbols and other characters (全角記号その他) / Chinese (中国語) / Surrogate pairs (サロゲートペア) / Line breaks (改行) / User-defined characters (外字)

  This notation can be used alone or in combination. For example, ``${半角英字,5}`` becomes 5 half-width alphabetic characters, and ``${半角数字,2}-${半角数字,4}`` becomes a string in which the parts other than ``-`` are converted.

* ``${binaryFile:path}`` (contents of a file)

  Used, for example, to store the data of a file in a BLOB column. The path is relative to the directory in which the data container (the Excel file in the Excel format, the directory with the same name as the test class in the YAML format, etc.) is placed. In the YAML format, to use a file placed in the same directory as the YAML file, write ``${binaryFile:<test class name>/<file name>}``.

* ``${attach:file path}`` (upload file)

  Used to specify an upload file as the value of an HTTP request parameter. Write the file path relative to the current directory at test execution (the project root directory).

Dates can be written in the following formats.

- ``yyyyMMddHHmmssSSS``
- ``yyyy-MM-dd HH:mm:ss.SSS`` (JDBC timestamp escape format)

The milliseconds, or the entire time part, can be omitted from the end of the value, and the omitted part is filled with zeros. When milliseconds are omitted, they are treated as 0 milliseconds, and when the entire time is omitted, it is treated as 00:00:00.000. For example, ``20210123123456`` is evaluated as "January 23, 2021, 12:34:56.000".

.. important::

  Expected values for columns of type ``java.sql.Timestamp`` must end with ``.0`` (example: ``"2010-01-01 12:34:56.0"``). Without the trailing ``.0``, the assertion fails.

How to write null, empty strings, line breaks, and special notation in each format is as follows.

For examples, see :ref:`Write special values such as null, empty strings, and line breaks <testdata_examples-special_notation>`.

.. rubric:: For Excel format

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,40,30

  * - Type of value
    - How to write
    - Remarks
  * - Ordinary string
    - ``abc``
    -
  * - null (stores null in the database)
    - ``null``, ``Null`` (half-width, case insensitive)
    -
  * - The string null
    - ``"null"``, ``"NULL"`` (enclosed in double quotes)
    - Treated as the string with the enclosing double quotes (full-width or half-width) removed
  * - Empty string
    - Empty cell
    -
  * - Number with leading zeros
    - ``001``
    -
  * - ``true``, ``false`` (strings)
    - ``true``
    -
  * - One half-width space
    - ``" "`` (enter ``"``, a space, and ``"`` in the cell)
    - The outer quotes are removed, leaving a space
  * - One double quote
    - ``"""`` (enter ``"``, ``"``, and ``"`` in the cell)
    - Only the outermost pair of quotes enclosing the value is removed. Double quotes in the middle of a value can be written as is without escaping; ``"ab"c"`` becomes ``ab"c``
  * - ``${systemTime}``, ``${updateTime}``, ``${setUpTime}``
    - ``${systemTime}``
    - Converted only when the value matches exactly
  * - ``${binaryFile:path}``
    - ``${binaryFile:path}``
    - The path is relative to the directory in which the data container is placed
  * - ``${character type,number of characters}``
    - ``${半角英字,10}``
    -
  * - Line break characters
    - ``\r`` (CR), a line break in the cell (Alt+Enter, LF)
    - With the default settings, only ``\r`` is converted. If ``\n`` is entered, it is not converted and remains as the two characters, a backslash and ``n``

A line break in a cell (Alt+Enter) is treated as LF. This is Excel's own behavior and is unrelated to the testing framework; to represent the line break code LF, simply insert a line break in the cell.

For examples, see :ref:`Write special values such as null, empty strings, and line breaks <testdata_examples-special_notation>`.

.. rubric:: For YAML format

The rules for quoting values are as described in the YAML format part of :ref:`Correspondence between test classes and test data <testdata_notation-file_structure>`.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,40,30

  * - Type of value
    - How to write
    - Remarks
  * - Ordinary string
    - ``"abc"``
    - Quotes required (to prevent type conversion)
  * - null (stores null in the database)
    - ``null`` (without quotes)
    - A lowercase ``null`` without quotes, or no value written, becomes null. ``NULL``, ``Null``, and ``~`` become strings
  * - The string null
    - ``"null"`` (with quotes)
    -
  * - Empty string
    - ``""``
    -
  * - Value consisting only of digits
    - ``"1"``, ``"001"``
    - Without quotes, ``1`` is converted to an integer. ``001`` remains a string even without quotes, but enclose it in quotes like other values
  * - ``true``, ``false`` (strings)
    - ``"true"``
    - Without quotes, the value is converted to a boolean value
  * - One half-width space
    - ``" "``
    -
  * - One double quote
    - ``'"'`` (YAML single quotes) or ``"\""``
    -
  * - ``${systemTime}``, ``${updateTime}``, ``${setUpTime}``
    - ``"${systemTime}"``
    - Converted only when the value matches exactly
  * - ``${binaryFile:path}``
    - ``"${binaryFile:path}"``
    - The path is relative to the directory in which the data container is placed
  * - ``${character type,number of characters}``
    - ``"${半角英字,10}"``
    -
  * - Line break characters
    - ``"\r"`` (CR), ``"\n"`` (LF)
    - The YAML parser converts them to control characters. A value that contains the two characters backslash and ``r`` (``"\\r"``) cannot be written. In the Excel format, these two characters are normally converted to CR, so the specification of the testing framework has no value that contains them. Writing such a value in the YAML format causes an error. However, for the messages for sending synchronous message (``expected_request_header_messages``, ``expected_request_body_messages``, ``response_header_messages``, and ``response_body_messages``), if ``LineSeparatorInterpreter`` is not set in the project's ``messagingTestDataParser``, these two characters are not converted to CR and are read as two characters even in the Excel format, so they can also be written in the YAML format (see :ref:`Line breaks in messages for sending synchronous message <testdata_converter-send_sync_line_separator>`). ``"\\n"`` remains as two characters, as in the Excel format

For examples, see :ref:`Write special values such as null, empty strings, and line breaks <testdata_examples-special_notation>`.

.. _testdata_notation-comment_and_marker:

Handle comments, marker columns, and empty entries
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Data blocks that have column names, such as table data and ``LIST_MAP``, have three notations for writing information that you do not want to include in the actual data.

* Comments

  Used when you want to leave supplementary information for readers that is not needed as a test data value.

* Marker columns

  If a column name is enclosed in half-width square brackets ``[ ]``, the column is treated as a "marker column" and is not read. This mechanism keeps columns that are placed only for the appearance of the test data out of the actual data. This function can be used in data types that have a row of column names.

* Empty entries

  An entry in which nothing is written is skipped. An empty string written as ``""`` is a value, and an entry in which all values are ``""`` is not skipped; it is read as an entry in which all columns are empty strings. This omission of empty entries is a different mechanism from the notation that represents blank lines in variable-length files with ``""`` (described above), and differs in that the entry itself of table data or a ``LIST_MAP`` is treated as nonexistent. This judgment is made before marker columns are excluded. Therefore, an entry that has values only in marker columns is not skipped. The values of the other columns are read as usual.

For examples, see :ref:`Handle comments, marker columns, and empty entries <testdata_examples-comment_and_marker>`.

.. rubric:: For Excel format

* Comments

  If the content of a cell starts with ``//``, that cell and the cells to its right are ignored when reading. To skip an entire row as a comment, start the first cell with ``//``. For example, as shown below, you can write the logical names of the table as a comment in the row below the row of column names, and add supplementary notes about a record as a comment at the end of the row.

  .. list-table::
    :class: white-space-normal
    :header-rows: 1
    :widths: 20,20,20,20,20

    * - NO
      - FIRST_NAME
      - LAST_NAME
      - ADDRESS
      -
    * - // Number
      - First name
      - Last name
      - Address
      -
    * - 0001
      - Andres
      - Segovia
      - Spain
      -
    * - 0002
      - Julian
      - Bream
      - England
      - // This record is added

* Marker columns

  Can be used in ``SETUP_TABLE``, ``EXPECTED_TABLE``, ``EXPECTED_COMPLETE_TABLE``, and ``LIST_MAP``. For example, in the following test data, the ``[no]`` column enclosed in half-width square brackets is ignored, so at test execution the data is equivalent to data that has only the two columns ``id`` and ``name``.

  .. list-table::
    :class: white-space-normal
    :header-rows: 1
    :widths: 20,40,40

    * - [no]
      - id
      - name
    * - 1
      - U0001
      - Yamada
    * - 2
      - U0002
      - Tanaka

* Empty entries

  A row is skipped when all of its cells are empty. Empty cells in rows that are not skipped become ``""``.

.. rubric:: For YAML format

* Comments

  ``#`` is used as the comment symbol and can be written either at the beginning or at the end of a line. To make an entire line a comment, write ``#`` at the beginning of the line. Writing ``#`` at the end of a line has the same effect as starting a cell other than the first with ``//`` in the Excel format (example: ``NUMBER_COL: "100"  # numeric column``).

* Marker columns

  Can be used in ``setup_tables``, ``expected_tables``, ``expected_complete_tables``, and ``list_maps``.

* Empty entries

  An element in ``rows:`` is skipped when it is an empty mapping (``{}``). In rows that are not skipped, omitted keys become null as described above.

For examples, see :ref:`Handle comments, marker columns, and empty entries <testdata_examples-comment_and_marker>`.
