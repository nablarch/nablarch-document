.. _testdata_examples:

Test Data Examples
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

.. _testdata_examples-data_block_types:

Data blocks and data types
--------------------------------------------------
An example of putting test shots, preparation data, and expected values together in one data section is shown below. For the specifications of data block identifiers and data types, see :ref:`Data blocks and data types <testdata_notation-data_block_types>`.

Put test shots, preparation data, and expected values together in one data section
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example verifies, with a request unit test, a Nablarch batch application that increments the order detail count of the order header table (``ORDER_HEADER``). One data section contains four data blocks with different purposes: the test shot list, preparation data, expected values, and the expected log. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the test shot list is shown below. Because there are many columns, the list is split into several parts here. In the actual sheet, write them continuously in one row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 8,32,20,20,20

  * - LIST_MAP=testShots
    -
    -
    -
    -
  * - no
    - description
    - expectedStatusCode
    - setUpTable
    - expectedTable
  * - 1
    - The order counter is incremented correctly
    - 0
    - default
    - default

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 8,17,17,25,17,16

  * - LIST_MAP=testShots
    -
    -
    -
    -
    -
  * - no
    - setUpFile
    - expectedFile
    - diConfig
    - requestPath
    - userId
  * - 1
    -
    -
    - nablarch/test/core/batch/BatchSample.xml
    - DBtoDBBatchSample
    - test

The column that refers to the expected log (``expectedLog``) points to the subsequent "LIST_MAP=expectedLog" data block.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 8,92

  * - LIST_MAP=testShots
    -
  * - no
    - expectedLog
  * - 1
    - expectedLog

An example of the preparation data is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - SETUP_TABLE=ORDER_HEADER
    -
    -
  * - ORDER_ID
    - ITEM_COUNT
    - REMARKS
  * - 10001
    - 10
    - Regular order
  * - 10002
    - 20
    - Bulk purchase

An example of the expected values is shown below. It verifies that the batch process increments ``ITEM_COUNT`` by 1 and updates ``UPDATE_DATE``.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 20,20,25,35

  * - EXPECTED_TABLE=ORDER_HEADER
    -
    -
    -
  * - ORDER_ID
    - ITEM_COUNT
    - REMARKS
    - UPDATE_DATE
  * - 10001
    - 11
    - Regular order
    - 2010-09-13 12:34:56.0
  * - 10002
    - 21
    - Bulk purchase
    - 2010-09-13 12:34:56.0

An example of the expected log is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 30,70

  * - LIST_MAP=expectedLog
    -
  * - logLevel
    - message1
  * - INFO
    - Order ID[10001]
  * - INFO
    - Order ID[10002]

The purpose of a data block is determined by the identifier in its first row. In this example, "LIST_MAP=testShots" is the test shot list, "SETUP_TABLE=ORDER_HEADER" is the preparation data, "EXPECTED_TABLE=ORDER_HEADER" is the expected values, and "LIST_MAP=expectedLog" is the expected log.

.. rubric:: For YAML format

The same content written in YAML format is as follows.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "The order counter is incremented correctly"
          expectedStatusCode: "0"
          setUpTable: "default"
          expectedTable: "default"
          setUpFile: ""
          expectedFile: ""
          diConfig: "nablarch/test/core/batch/BatchSample.xml"
          requestPath: "DBtoDBBatchSample"
          userId: "test"
          expectedLog: "expectedLog"
    - id: expectedLog
      rows:
        - logLevel: "INFO"
          message1: "Order ID[10001]"
        - logLevel: "INFO"
          message1: "Order ID[10002]"

  setup_tables:
    - table: ORDER_HEADER
      rows:
        - ORDER_ID: "10001"
          ITEM_COUNT: "10"
          REMARKS: "Regular order"
        - ORDER_ID: "10002"
          ITEM_COUNT: "20"
          REMARKS: "Bulk purchase"

  expected_tables:
    - table: ORDER_HEADER
      rows:
        - ORDER_ID: "10001"
          ITEM_COUNT: "11"
          REMARKS: "Regular order"
          UPDATE_DATE: "2010-09-13 12:34:56.0"
        - ORDER_ID: "10002"
          ITEM_COUNT: "21"
          REMARKS: "Bulk purchase"
          UPDATE_DATE: "2010-09-13 12:34:56.0"

The purpose of a data block is determined by the top-level key. In this example, ``id: testShots`` of ``list_maps:`` is the test shot list, ``setup_tables:`` is the preparation data, and ``expected_tables:`` is the expected values. Entries of ``list_maps:`` with any ID, such as the expected log, can also be written side by side in the same file.

.. _testdata_examples-group_id:

Selecting data by group ID
--------------------------------------------------
An example of using different preparation data and expected values for each test shot is shown below. For the specifications of group IDs, see :ref:`Selecting data by group ID <testdata_notation-group_id>`.

Use different preparation data and expected values for each test shot
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example runs two test shots against the order detail table (``ORDER_DETAIL``): a normal order with one detail line and a large order with two detail lines. Examples are shown for both Excel format and YAML format. The values written in the ``setUpTable`` and ``expectedTable`` columns of the test shot list become group IDs, and the data blocks that have those group IDs are used.

In tests of Nablarch batch applications and messaging, for table data blocks, those without a group ID (the default group) are also used. Because this example has no data block without a group ID, the result is as shown in the following table for tests of any processing architecture.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,25,50

  * - Test shot
    - Value of ``setUpTable``
    - Data block that is loaded
  * - 1 (normal order)
    - ``case01``
    - ``SETUP_TABLE`` with group ID ``case01``
  * - 2 (large order)
    - ``case02``
    - ``SETUP_TABLE`` with group ID ``case02``

Likewise for the ``expectedTable`` column, the expected value data block that has the same group ID as the written value is used for verification.

.. rubric:: For Excel format

Write the group ID in half-width square brackets immediately after the data type name in the identifier row. An example of the test shot list is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,25,25,20,20

  * - LIST_MAP=testShots
    -
    -
    -
    -
  * - no
    - description
    - expectedStatusCode
    - setUpTable
    - expectedTable
  * - 1
    - Normal order
    - 0
    - case01
    - case01
  * - 2
    - Large order
    - 0
    - case02
    - case02

An example of the preparation data for test shot 1 is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - SETUP_TABLE[case01]=ORDER_DETAIL
    -
    -
    -
  * - ORDER_ID
    - PRODUCT_CODE
    - QUANTITY
    - UNIT_PRICE
  * - 1001
    - P-001
    - 5
    - 1500

An example of the expected values for test shot 1 is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - EXPECTED_TABLE[case01]=ORDER_DETAIL
    -
    -
    -
  * - ORDER_ID
    - PRODUCT_CODE
    - QUANTITY
    - UNIT_PRICE
  * - 1001
    - P-001
    - 5
    - 1500

An example of the preparation data for test shot 2 is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - SETUP_TABLE[case02]=ORDER_DETAIL
    -
    -
    -
  * - ORDER_ID
    - PRODUCT_CODE
    - QUANTITY
    - UNIT_PRICE
  * - 2001
    - P-003
    - 100
    - 500
  * - 2001
    - P-004
    - 200
    - 300

An example of the expected values for test shot 2 is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - EXPECTED_TABLE[case02]=ORDER_DETAIL
    -
    -
    -
  * - ORDER_ID
    - PRODUCT_CODE
    - QUANTITY
    - UNIT_PRICE
  * - 2001
    - P-003
    - 100
    - 500
  * - 2001
    - P-004
    - 200
    - 300

.. important::

  Write data blocks with the same group ID consecutively in the sheet (see :ref:`Selecting data by group ID <testdata_notation-group_id>`).

.. rubric:: For YAML format

Write the group ID with the ``group_id:`` key of each entry.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "Normal order"
          expectedStatusCode: "0"
          setUpTable: "case01"
          expectedTable: "case01"
        - no: "2"
          description: "Large order"
          expectedStatusCode: "0"
          setUpTable: "case02"
          expectedTable: "case02"

  setup_tables:
    - group_id: case01
      table: ORDER_DETAIL
      rows:
        - ORDER_ID: "1001"
          PRODUCT_CODE: "P-001"
          QUANTITY: "5"
          UNIT_PRICE: "1500"
    - group_id: case02
      table: ORDER_DETAIL
      rows:
        - ORDER_ID: "2001"
          PRODUCT_CODE: "P-003"
          QUANTITY: "100"
          UNIT_PRICE: "500"
        - ORDER_ID: "2001"
          PRODUCT_CODE: "P-004"
          QUANTITY: "200"
          UNIT_PRICE: "300"

  expected_tables:
    - group_id: case01
      table: ORDER_DETAIL
      rows:
        - ORDER_ID: "1001"
          PRODUCT_CODE: "P-001"
          QUANTITY: "5"
          UNIT_PRICE: "1500"
    - group_id: case02
      table: ORDER_DETAIL
      rows:
        - ORDER_ID: "2001"
          PRODUCT_CODE: "P-003"
          QUANTITY: "100"
          UNIT_PRICE: "500"
        - ORDER_ID: "2001"
          PRODUCT_CODE: "P-004"
          QUANTITY: "200"
          UNIT_PRICE: "300"

.. _testdata_examples-test_shots:

Write the test shot list (testShots)
--------------------------------------------------
Examples of the test shot list (``testShots``) are shown for each processing architecture. This is one of the data blocks that use the ``LIST_MAP`` data type. Examples of other data blocks that use the same data type are shown later in :ref:`Write LIST_MAP data <testdata_examples-list_map>`. For the specifications of the columns that can be used, see :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`.

Write the test shot list for a web application
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example runs two test shots: a normal case and an authentication error. In the ``context`` column, specify the ID of a ``LIST_MAP`` that contains the request ID, the executing user, and the HTTP method. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the test shot list is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 8,20,15,20,17,20

  * - LIST_MAP=testShots
    -
    -
    -
    -
    -
  * - no
    - description
    - isValidToken
    - expectedStatusCode
    - forwardUri
    - context
  * - 1
    - Normal case
    - true
    - 200
    - /success
    - context001
  * - 2
    - Authentication error
    - false
    - 400
    - /error
    - context002

Write the request parameters in a ``LIST_MAP`` with the ID ``requestParams`` that has as many rows as there are test shots (see :ref:`Write LIST_MAP data <testdata_examples-list_map>`). Write one ``LIST_MAP`` referenced from the ``context`` column for each test shot. An example of the first one is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - LIST_MAP=context001
    -
    -
  * - REQUEST_ID
    - USER_ID
    - HTTP_METHOD
  * - REQ_001
    - user001
    - POST

An example of the second one is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - LIST_MAP=context002
    -
    -
  * - REQUEST_ID
    - USER_ID
    - HTTP_METHOD
  * - REQ_002
    - user002
    - POST

.. rubric:: For YAML format

Under ``list_maps:``, write ``testShots`` and the referenced ``LIST_MAP`` entries side by side.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "Normal case"
          isValidToken: "true"
          expectedStatusCode: "200"
          forwardUri: "/success"
          context: "context001"
        - no: "2"
          description: "Authentication error"
          isValidToken: "false"
          expectedStatusCode: "400"
          forwardUri: "/error"
          context: "context002"
    - id: context001
      rows:
        - REQUEST_ID: "REQ_001"
          USER_ID: "user001"
          HTTP_METHOD: "POST"
    - id: context002
      rows:
        - REQUEST_ID: "REQ_002"
          USER_ID: "user002"
          HTTP_METHOD: "POST"

Write the test shot list for a Nablarch batch application
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example runs two test shots: one that processes only the database and one that uses an input file. For the latter, write a group ID in the ``setUpFile`` column to associate it with the file data block that has the same group ID. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the test shot list is shown below. Because there are many columns, the list is split into the first half and the second half here. In the actual sheet, write them continuously in one row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 8,27,20,45

  * - LIST_MAP=testShots
    -
    -
    -
  * - no
    - description
    - expectedStatusCode
    - diConfig
  * - 1
    - Updated correctly
    - 0
    - nablarch/test/core/batch/BatchSample.xml
  * - 2
    - With input file
    - 0
    - nablarch/test/core/batch/BatchSample.xml

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,45,20,25

  * - LIST_MAP=testShots
    -
    -
    -
  * - no
    - requestPath
    - userId
    - setUpFile
  * - 1
    - DBtoDBBatchSample
    - test
    -
  * - 2
    - FileToFileBatchSample
    - test
    - case2

.. rubric:: For YAML format

Write it in the ``id: testShots`` entry of ``list_maps:``.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "Updated correctly"
          expectedStatusCode: "0"
          diConfig: "nablarch/test/core/batch/BatchSample.xml"
          requestPath: "DBtoDBBatchSample"
          userId: "test"
          setUpFile: ""
        - no: "2"
          description: "With input file"
          expectedStatusCode: "0"
          diConfig: "nablarch/test/core/batch/BatchSample.xml"
          requestPath: "FileToFileBatchSample"
          userId: "test"
          setUpFile: "case2"

Write the test shot list for messaging
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example verifies sending and receiving of messages. Write the group ID of the request message in the ``expectedMessage`` column and the group ID of the response message in the ``responseMessage`` column. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the test shot list is shown below. Because there are many columns, the list is split into the first half and the second half here. In the actual sheet, write them continuously in one row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 8,25,20,47

  * - LIST_MAP=testShots
    -
    -
    -
  * - no
    - description
    - expectedStatusCode
    - diConfig
  * - 1
    - Message sending and receiving test
    - 0
    - batch-test-component-configuration.xml

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 8,25,22,22,23

  * - LIST_MAP=testShots
    -
    -
    -
    -
  * - no
    - requestPath
    - userId
    - expectedMessage
    - responseMessage
  * - 1
    - BM21AA0106
    - batch_user
    - case1
    - res_case1

.. rubric:: For YAML format

Write it in the ``id: testShots`` entry of ``list_maps:``.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "Message sending and receiving test"
          expectedStatusCode: "0"
          diConfig: "batch-test-component-configuration.xml"
          requestPath: "BM21AA0106"
          userId: "batch_user"
          expectedMessage: "case1"
          responseMessage: "res_case1"

Write the test shot list for entity validation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example verifies the required input check validation. Entity validation is a column system separate from the others and uses ``title``, ``expectedMessageId1``, and ``propertyName1``. Paired with the test shot list, write the input parameters in a ``LIST_MAP`` with the reserved ID ``params``. Make the rows of ``params`` correspond to the rows of the test shot list in the same order, and make the numbers of rows match. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the test shot list and the input parameters is shown below. Leaving ``userName`` of the input parameters blank causes a required input check error.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - LIST_MAP=testShots
    -
    -
  * - title
    - expectedMessageId1
    - propertyName1
  * - Required check
    - errors.required
    - userName

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - LIST_MAP=params
    -
    -
  * - userName
    - password
    -
  * -
    - password1
    -

.. rubric:: For YAML format

Write them in the ``id: testShots`` and ``id: params`` entries of ``list_maps:``.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - title: "Required check"
          expectedMessageId1: "errors.required"
          propertyName1: "userName"
    - id: params
      rows:
        - userName: ""
          password: "password1"

.. _testdata_examples-list_map:

Write LIST_MAP data
--------------------------------------------------
Examples of general-purpose key-value data (``LIST_MAP``) are shown for each purpose. Among the data blocks that use this data type, the test shot list (``testShots``) is covered earlier in :ref:`Write the test shot list (testShots) <testdata_examples-test_shots>`. For the notation specifications, see :ref:`Write LIST_MAP data <testdata_notation-list_map>`.

Write request parameters
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example writes the HTTP request parameters sent to an order search screen. ``requestParams`` is a reserved ID, and the ``LIST_MAP`` with this ID is read as the request parameters. Because its rows correspond to the test shot list row by row, the test shot number and description are written as marker columns (``[no]`` and ``[desc]``) to make the correspondence clear. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the request parameters is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,20,15,20,20,15

  * - LIST_MAP=requestParams
    -
    -
    -
    -
    -
  * - [no]
    - memberId
    - orderStatus
    - fromDate
    - toDate
    - [desc]
  * - 1
    - 0000000101
    - 1
    - 2024-04-01
    - 2024-04-30
    - April order search
  * - 2
    - 0000000102
    -
    - 2024-01-01
    -
    - Search all

.. rubric:: For YAML format

Write them in the ``id: requestParams`` entry of ``list_maps:``. Enclose the keys of marker columns in double quotes to avoid conflicts with the YAML array syntax.

.. code-block:: yaml

  list_maps:
    - id: requestParams
      rows:
        - "[no]": "1"
          memberId: "0000000101"
          orderStatus: "1"
          fromDate: "2024-04-01"
          toDate: "2024-04-30"
          "[desc]": "April order search"
        - "[no]": "2"
          memberId: "0000000102"
          orderStatus: ""
          fromDate: "2024-01-01"
          toDate: ""
          "[desc]": "Search all"

Write the expected log
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example verifies the log output by a batch process. Associate it by writing the ID of this ``LIST_MAP`` in the ``expectedLog`` column of the test shot list. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the expected log is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,75

  * - LIST_MAP=expectedLog
    -
  * - logLevel
    - message1
  * - INFO
    - Processed the order of member ID[0000000101]
  * - INFO
    - Processed the order of member ID[0000000102]

.. rubric:: For YAML format

Write it in the ``id: expectedLog`` entry of ``list_maps:``. ``LIST_MAP`` entries with different purposes can be written side by side under the same top-level key.

.. code-block:: yaml

  list_maps:
    - id: requestParams   # Request parameters shown above (excerpt)
      rows:
        - "[no]": "1"
          memberId: "0000000101"
    - id: expectedLog
      rows:
        - logLevel: "INFO"
          message1: "Processed the order of member ID[0000000101]"
        - logLevel: "INFO"
          message1: "Processed the order of member ID[0000000102]"

.. _testdata_examples-charset_and_length:

Write test data for character types and string lengths
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example writes, for an entity unit test, whether empty input is allowed, the string length, and the allowed character types for each property. Write one row per property, and specify the ID of this ``LIST_MAP`` in the test method. The case where Bean Validation is used is shown here. For the column specifications, see :ref:`Entity Unit Test <entity_unit_test>`. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example that contains only the required columns is shown below. Because there are many columns, they are split here into the string length conditions, the half-width character types, and the full-width and other character types. In the actual sheet, write them continuously in one row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 22,12,7,7,52

  * - LIST_MAP=charsetAndLength
    -
    -
    -
    -
  * - propertyName
    - allowEmpty
    - min
    - max
    - messageIdWhenNotApplicable
  * - userName
    - x
    - 5
    - 50
    - {nablarch.core.validation.ee.SystemChar.message}
  * - address
    - o
    -
    - 100
    - {nablarch.core.validation.ee.SystemChar.message}

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 28,18,18,18,18

  * - LIST_MAP=charsetAndLength
    -
    -
    -
    -
  * - propertyName
    - 半角英字
    - 半角数字
    - 半角記号
    - 半角カナ
  * - userName
    - o
    - o
    - x
    - x
  * - address
    - x
    - x
    - x
    - x

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 19,9,9,9,9,9,9,9,9,9

  * - LIST_MAP=charsetAndLength
    -
    -
    -
    -
    -
    -
    -
    -
    -
  * - propertyName
    - 全角英字
    - 全角数字
    - 全角ひらがな
    - 全角カタカナ
    - 全角漢字
    - 全角記号その他
    - 中国語
    - サロゲートペア
    - 改行
  * - userName
    - x
    - x
    - x
    - x
    - x
    - x
    - x
    - x
    - x
  * - address
    - o
    - o
    - o
    - o
    - o
    - o
    - x
    - x
    - x

Columns with no value, such as ``min`` of ``address``, are also kept as blank cells. For the omitted ``messageIdWhenEmptyInput`` and ``messageIdWhenInvalidLength``, the default values configured in :ref:`Entity Unit Test Settings <entity_unit_test_setting>` are used.

.. rubric:: For YAML format

Write it in the ``id: charsetAndLength`` entry of ``list_maps:``. The character type columns become Japanese keys.

.. code-block:: yaml

  list_maps:
    - id: charsetAndLength
      rows:
        - propertyName: "userName"
          allowEmpty: "x"
          min: "5"
          max: "50"
          messageIdWhenNotApplicable: "{nablarch.core.validation.ee.SystemChar.message}"
          半角英字: "o"
          半角数字: "o"
          半角記号: "x"
          半角カナ: "x"
          全角英字: "x"
          全角数字: "x"
          全角ひらがな: "x"
          全角カタカナ: "x"
          全角漢字: "x"
          全角記号その他: "x"
          中国語: "x"
          サロゲートペア: "x"
          改行: "x"
        - propertyName: "address"
          allowEmpty: "o"
          min: ""
          max: "100"
          messageIdWhenNotApplicable: "{nablarch.core.validation.ee.SystemChar.message}"
          半角英字: "x"
          半角数字: "x"
          半角記号: "x"
          半角カナ: "x"
          全角英字: "o"
          全角数字: "o"
          全角ひらがな: "o"
          全角カタカナ: "o"
          全角漢字: "o"
          全角記号その他: "o"
          中国語: "x"
          サロゲートペア: "x"
          改行: "x"

.. _testdata_examples-setter_and_getter:

Write test data for setters and getters
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example writes, for an entity unit test, the value passed to the setter and the expected value obtained from the getter for each property. Write one row per property. For the column specifications, see :ref:`Entity Unit Test <entity_unit_test>`. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of property names, values passed to the setters, and expected values obtained from the getters is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 26,37,37

  * - LIST_MAP=setterAndGetter
    -
    -
  * - name
    - set
    - get
  * - userName
    - yamada0001
    - yamada0001
  * - address
    - 東京都新宿区
    - 東京都新宿区
  * - birthday
    - 1998-08-07
    - 1998-08-07

Write a ``java.util.Date`` property such as ``birthday`` in ``yyyy-MM-dd`` format or ``yyyy-MM-dd HH:mm:ss`` format.

.. rubric:: For YAML format

Write it in the ``id: setterAndGetter`` entry of ``list_maps:``.

.. code-block:: yaml

  list_maps:
    - id: setterAndGetter
      rows:
        - name: "userName"
          set: "yamada0001"
          get: "yamada0001"
        - name: "address"
          set: "東京都新宿区"
          get: "東京都新宿区"
        - name: "birthday"
          set: "1998-08-07"
          get: "1998-08-07"

.. _testdata_examples-table_data:

Write table data
--------------------------------------------------
Examples of test data corresponding to database tables (``SETUP_TABLE``, ``EXPECTED_TABLE``, and ``EXPECTED_COMPLETE_TABLE``) are shown for each purpose. For the notation specifications, see :ref:`Write table data <testdata_notation-table_data>`.

Write preparation data (SETUP_TABLE)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example registers initial data in the member table (``MEMBER``). It covers the kinds of values handled in actual tables: numbers, decimals, NULL, and binary data. Examples are shown for both Excel format and YAML format.

.. important::

  The primary key column (``MEMBER_ID`` in this example) cannot be omitted.

.. rubric:: For Excel format

An example of the preparation data is shown below. Because there are many columns, the data is split into the first half and the second half here. In the actual sheet, write them continuously in one row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 30,25,20,25

  * - SETUP_TABLE=MEMBER
    -
    -
    -
  * - MEMBER_ID
    - NAME
    - RANK
    - SCORE
  * - 0000000101
    - 山田太郎
    - 1
    - 85000
  * - 0000000102
    - 鈴木花子
    - 2
    - Null

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,15,25,35

  * - SETUP_TABLE=MEMBER
    -
    -
    -
  * - MEMBER_ID
    - RATE
    - PROFILE
    - PHOTO
  * - 0000000101
    - 1.5
    - Gold
    - ${binaryFile:testdata.txt}
  * - 0000000102
    - 2.25
    - Silver
    - ${binaryFile:member_photo.jpg}

``Null`` in the ``SCORE`` column is registered as Java null. ``${binaryFile:path}`` in the ``PHOTO`` column is a notation that reads the content of the specified file as binary data.

.. rubric:: For YAML format

In ``rows:`` of ``setup_tables:``, write each row as one object.

.. code-block:: yaml

  setup_tables:
    - table: MEMBER
      rows:
        - MEMBER_ID: "0000000101"
          NAME: "山田太郎"
          RANK: "1"
          SCORE: "85000"
          RATE: "1.5"
          PROFILE: "Gold"
          PHOTO: "${binaryFile:testdata.txt}"
        - MEMBER_ID: "0000000102"
          NAME: "鈴木花子"
          RANK: "2"
          SCORE: null
          RATE: "2.25"
          PROFILE: "Silver"
          PHOTO: "${binaryFile:member_photo.jpg}"

Writing an unquoted ``null``, as in the ``SCORE`` column, results in Java null. When quoted as ``"null"``, it becomes the string ``null``.

Write expected values (EXPECTED_TABLE and EXPECTED_COMPLETE_TABLE)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example verifies, after a batch process runs, the scores in the member table (``MEMBER``) and the state of the order header table (``ORDER_HEADER``). For the member table, only the columns to be verified are written and compared with ``EXPECTED_TABLE``. For the order header table, the comparison with ``EXPECTED_COMPLETE_TABLE`` also checks that the columns not written contain default values. "Not written" here means that the column name itself is not written. If the column name is written and only the value is left empty, the column is not filled with the default value. Because rows of expected values are matched by primary key, the order in which they are written does not matter, but every row that exists in the table must be written. Examples are shown for both Excel format and YAML format.

.. important::

  In Excel format, write ``EXPECTED_TABLE`` and ``EXPECTED_COMPLETE_TABLE`` grouped by data type (see :ref:`Selecting data by group ID <testdata_notation-group_id>`).

.. rubric:: For Excel format

An example of expected values that excludes omitted columns from the comparison is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 22,18,12,18,30

  * - EXPECTED_TABLE=MEMBER
    -
    -
    -
    -
  * - MEMBER_ID
    - NAME
    - RANK
    - SCORE
    - UPDATED_DATE
  * - 0000000101
    - 山田太郎
    - 1
    - 87500
    - 2024-04-01 09:00:00.0
  * - 0000000102
    - 鈴木花子
    - 2
    - 42000
    - 2024-04-01 09:00:00.0

An example of expected values that fills omitted columns with default values for the comparison is shown below. Here, the ``UPDATE_DATE`` column is not written in the column name row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - EXPECTED_COMPLETE_TABLE=ORDER_HEADER
    -
    -
  * - ORDER_ID
    - ITEM_COUNT
    - STATUS
  * - 10001
    - 3
    - 1
  * - 10002
    - 5
    - 1

.. rubric:: For YAML format

Because ``expected_tables:`` and ``expected_complete_tables:`` are separate top-level keys, they can be written side by side in the same file.

.. code-block:: yaml

  expected_tables:
    - table: MEMBER
      rows:
        - MEMBER_ID: "0000000101"
          NAME: "山田太郎"
          RANK: "1"
          SCORE: "87500"
          UPDATED_DATE: "2024-04-01 09:00:00.0"
        - MEMBER_ID: "0000000102"
          NAME: "鈴木花子"
          RANK: "2"
          SCORE: "42000"
          UPDATED_DATE: "2024-04-01 09:00:00.0"

  # UPDATE_DATE is not written in any row, so it is compared as containing the default value
  expected_complete_tables:
    - table: ORDER_HEADER
      rows:
        - ORDER_ID: "10001"
          ITEM_COUNT: "3"
          STATUS: "1"
        - ORDER_ID: "10002"
          ITEM_COUNT: "5"
          STATUS: "1"

.. _testdata_examples-empty_table:

Write table data with zero rows
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example runs a batch process with the order header table (``ORDER_HEADER``) emptied, so that there is no data to process, and verifies that the table still has no records after the process. Making the preparation data zero rows empties the table, and making the expected values zero rows verifies that there are no records. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the preparation data is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - SETUP_TABLE=ORDER_HEADER
    -
    -
  * - ORDER_ID
    - ITEM_COUNT
    - STATUS

An example of the expected values is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - EXPECTED_TABLE=ORDER_HEADER
    -
    -
  * - ORDER_ID
    - ITEM_COUNT
    - STATUS

Both are written only up to the column name row, with no data rows.

If no column name is written at all, place a single marker column in the column name row. The following example uses ``[EMPTY]``. Any name can be used as long as it is enclosed in half-width square brackets.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - SETUP_TABLE=ORDER_HEADER
    -
    -
  * - [EMPTY]
    -
    -

.. rubric:: For YAML format

Write an empty array in ``rows:``.

.. code-block:: yaml

  setup_tables:
    - table: ORDER_HEADER
      rows: []

  expected_tables:
    - table: ORDER_HEADER
      rows: []

Write test data for numbering
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
For a process that uses table numbering, write the preparation data and expected values of the numbering table, and the expected values of the business table in which the numbered value is registered. Here, an example that tests numbering for the numbering target ID ``1101`` is shown. Examples are shown for both Excel format and YAML format.

.. tip::

  This example assumes that numbering is performed only once in the test. Therefore, the expected value of the numbering table is "the preparation data value + 1".

.. rubric:: For Excel format

An example of the preparation data of the numbering table is shown below. In the preparation data, write only the records of the numbering targets used within the scope of the test.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 50,50

  * - SETUP_TABLE=TEST_SBN_TBL
    -
  * - ID_COL
    - NO_COL
  * - 1101
    - 100

An example of the expected values of the numbering table is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 50,50

  * - EXPECTED_TABLE=TEST_SBN_TBL
    -
  * - ID_COL
    - NO_COL
  * - 1101
    - 101

An example of the expected values of the business table in which the numbered value is registered is shown below. The numbered value is registered in ``USER_ID``.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - EXPECTED_TABLE=USER_INFO
    -
    -
  * - USER_ID
    - KANJI_NAME
    - KANA_NAME
  * - 0000000101
    - 漢字名
    - ｶﾅﾒｲ

.. rubric:: For YAML format

The same content written in YAML format is as follows.

.. code-block:: yaml

  setup_tables:
    - table: TEST_SBN_TBL
      rows:
        - ID_COL: "1101"
          NO_COL: "100"

  expected_tables:
    - table: TEST_SBN_TBL
      rows:
        - ID_COL: "1101"
          NO_COL: "101"
    - table: USER_INFO
      rows:
        - USER_ID: "0000000101"
          KANJI_NAME: "漢字名"
          KANA_NAME: "ｶﾅﾒｲ"

.. _testdata_examples-file_data:

Write file data
--------------------------------------------------
Examples of test data for fixed-length files and variable-length files are shown for each purpose. For the notation specifications, see :ref:`Write file data <testdata_notation-file_data>`.

In Excel format, write the record type in the first element of the record type row and the field names in the subsequent elements. The correspondence between the Excel format rows and the YAML format keys that express the same content is as follows.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 50,50

  * - Excel format row
    - YAML format key
  * - Identifier row ("SETUP_FIXED[group ID]=file path")
    - ``path``, ``type``, and ``group_id``
  * - Record type row
    - ``record_type`` and ``name`` of ``fields:``
  * - Data type row and field length row
    - ``type`` and ``length`` of ``fields:``
  * - Data row
    - Array of values in ``rows:``

Write a fixed-length file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example verifies a batch process that reads and processes a fixed-length input file and writes the results to a fixed-length output file. The preparation file and the expected value file are written in the same format, differing only in the data type. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the input file is shown below. Leave the first element of each data row empty.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - SETUP_FIXED=work/input.txt
    -
    -
    -
  * - DATA
    - ID
    - COUNTER
    - MESSAGE
  * -
    - 半角
    - 数値
    - 半角
  * -
    - 5
    - 5
    - 10
  * -
    - 10001
    - 10
    - hello
  * -
    - 10002
    - 20
    - good bye.

Write the expected values of the output file in the same format.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - EXPECTED_FIXED=work/output.txt
    -
    -
    -
  * - DATA
    - ID
    - COUNTER
    - MESSAGE
  * -
    - 半角
    - 数値
    - 半角
  * -
    - 5
    - 5
    - 10
  * -
    - 10001
    - 11
    - HELLO
  * -
    - 10002
    - 21
    - GOOD BYE.

.. rubric:: For YAML format

In each entry of ``setup_files:`` and ``expected_files:``, write ``path``, ``type``, and ``records``.

.. code-block:: yaml

  setup_files:
    - path: work/input.txt
      type: fixed
      records:
        - record_type: DATA
          fields:
            - {name: ID,      type: 半角, length: 5}
            - {name: COUNTER, type: 数値, length: 5}
            - {name: MESSAGE, type: 半角, length: 10}
          rows:
            - ["10001", "10", "hello"]
            - ["10002", "20", "good bye."]

  expected_files:
    - path: work/output.txt
      type: fixed
      records:
        - record_type: DATA
          fields:
            - {name: ID,      type: 半角, length: 5}
            - {name: COUNTER, type: 数値, length: 5}
            - {name: MESSAGE, type: 半角, length: 10}
          rows:
            - ["10001", "11", "HELLO"]
            - ["10002", "21", "GOOD BYE."]

Write a variable-length file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example uses a CSV customer data file as input. It differs from a fixed-length file in that field lengths are not written and the field separator is specified with a directive. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the input file is shown below. For a variable-length file, do not write the field length row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - SETUP_VARIABLE=input/data.csv
    -
    -
    -
  * - field-separator
    - ,
    -
    -
  * - DATA
    - USER_ID
    - USER_NAME
    - AMOUNT
  * -
    - 半角
    - 全角
    - 半角
  * -
    - 001
    - 山田太郎
    - 5000
  * -
    - 002
    - 鈴木花子
    - 3000

.. rubric:: For YAML format

Specify ``type: variable`` and omit ``length`` from each element of ``fields:``.

.. code-block:: yaml

  setup_files:
    - path: input/data.csv
      type: variable
      directives:
        field-separator: ","
      records:
        - record_type: DATA
          fields:
            - {name: USER_ID,   type: 半角}
            - {name: USER_NAME, type: 全角}
            - {name: AMOUNT,    type: 半角}
          rows:
            - ["001", "山田太郎", "5000"]
            - ["002", "鈴木花子", "3000"]

Write a multi-layout file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example handles a transfer request file in which header records and data records are mixed. Multiple record layouts are written in one data block. Examples are shown for both Excel format and YAML format.

.. important::

  Within the data block of one fixed-length file, make the record lengths of all record layouts the same. In this example, FILLER is placed in the header record so that the total field length is 40 bytes.

.. rubric:: For Excel format

An example of the input file is shown below. When a new record type row is written after the data rows, the rows from there are treated as the next record layout.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - SETUP_FIXED=input/multi.dat
    -
    -
    -
  * - HEADER
    - SEQ
    - TYPE
    - FILLER
  * -
    - 半角
    - 半角
    - 半角
  * -
    - 4
    - 2
    - 34
  * -
    - H001
    - 01
    -
  * - DATA
    - USER_ID
    - AMOUNT
    - NOTE
  * -
    - 半角
    - 数値
    - 全角
  * -
    - 10
    - 10
    - 20
  * -
    - 001
    - 5000
    - 備考

.. rubric:: For YAML format

Write multiple record layouts side by side in the ``records:`` array.

.. code-block:: yaml

  setup_files:
    - path: input/multi.dat
      type: fixed
      records:
        - record_type: HEADER
          fields:
            - {name: SEQ,    type: 半角, length: 4}
            - {name: TYPE,   type: 半角, length: 2}
            - {name: FILLER, type: 半角, length: 34}
          rows:
            - ["H001", "01", ""]
        - record_type: DATA
          fields:
            - {name: USER_ID, type: 半角, length: 10}
            - {name: AMOUNT,  type: 数値, length: 10}
            - {name: NOTE,    type: 全角, length: 20}
          rows:
            - ["001", "5000", "備考"]

Specify directives for a fixed-length file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example reads a customer data file with the character encoding and the positive sign nibble of zoned decimals specified explicitly. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the input file is shown below. Place the directive rows before the record definition.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - SETUP_FIXED=input/data.dat
    -
    -
    -
  * - text-encoding
    - MS932
    -
    -
  * - positive-zone-sign-nibble
    - C
    -
    -
  * - DATA
    - USER_ID
    - USER_NAME
    - AMOUNT
  * -
    - 半角
    - 全角
    - 数値
  * -
    - 10
    - 20
    - 10
  * -
    - 001
    - 山田太郎
    - 5000
  * -
    - 002
    - 鈴木花子
    - 3000

.. rubric:: For YAML format

Write the directives in the ``directives:`` object in ``key: value`` format.

.. code-block:: yaml

  setup_files:
    - path: input/data.dat
      type: fixed
      directives:
        text-encoding: MS932
        positive-zone-sign-nibble: C
      records:
        - record_type: DATA
          fields:
            - {name: USER_ID,   type: 半角, length: 10}
            - {name: USER_NAME, type: 全角, length: 20}
            - {name: AMOUNT,    type: 数値, length: 10}
          rows:
            - ["001", "山田太郎", "5000"]
            - ["002", "鈴木花子", "3000"]

Specify directives for a variable-length file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example handles a tab-separated file with CRLF line breaks. How to write the tab character differs depending on the format. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the input file is shown below. Enter the tab character in the cell as ``\t`` (two characters: a backslash and ``t``). The testing framework converts it into a tab character.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 34,33,33

  * - SETUP_VARIABLE=input/data.tsv
    -
    -
  * - field-separator
    - \\t
    -
  * - record-separator
    - CRLF
    -
  * - DATA
    - FIELD1
    - FIELD2
  * -
    - 半角
    - 半角
  * -
    - value1
    - value2

.. rubric:: For YAML format

Write the tab character as ``"\\t"``. In YAML, ``"\t"`` becomes an actual tab character, so escape the backslash. Similarly, if ``record-separator`` is written as ``"\r\n"``, it becomes actual control characters, the value is removed, and the separator is lost. Because no error occurs in this case, specify the line break code with a symbol such as ``CRLF``.

.. code-block:: yaml

  setup_files:
    - path: input/data.tsv
      type: variable
      directives:
        field-separator: "\\t"
        record-separator: CRLF
      records:
        - record_type: DATA
          fields:
            - {name: FIELD1, type: 半角}
            - {name: FIELD2, type: 半角}
          rows:
            - ["value1", "value2"]

Write values that contain commas
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example shows a CSV file in which a field value itself contains a comma. When the ``quoting-delimiter`` directive is specified, commas within a range enclosed in double quotes are not treated as separators. Examples are shown for both Excel format and YAML format.

.. tip::

  To include a double quote character itself within a quoted range, escape it by writing it twice as ``""`` (compliant with RFC 4180).

.. rubric:: For Excel format

An example of the expected values is shown below. Only one character can be specified for ``quoting-delimiter``. To specify a single double quote character, write ``"""`` in the cell. Because one outer layer of double quotes written in a cell is removed when it is read, writing only the single character ``"`` causes an error when it is read.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - EXPECTED_VARIABLE=output/data.csv
    -
    -
    -
  * - field-separator
    - ,
    -
    -
  * - quoting-delimiter
    - ``"""``
    -
    -
  * - DATA
    - USER_ID
    - NOTE
    - AMOUNT
  * -
    - 半角
    - 半角
    - 半角
  * -
    - 001
    - ``"hello, world"``
    - 5000

.. rubric:: For YAML format

Write ``"\""`` for ``quoting-delimiter``. Do not add double quotes to the value itself. In Excel format, one outer layer of double quotes written in a cell is removed when it is read, but this removal is not performed in YAML format, so write the value without the enclosing quotes.

.. code-block:: yaml

  expected_files:
    - path: output/data.csv
      type: variable
      directives:
        field-separator: ","
        quoting-delimiter: "\""
      records:
        - record_type: DATA
          fields:
            - {name: USER_ID, type: 半角}
            - {name: NOTE,    type: 半角}
            - {name: AMOUNT,  type: 半角}
          rows:
            - ["001", "hello, world", "5000"]

Switch files by group ID
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example uses a different input file for each test shot. The data block without a group ID corresponds to processing a single record, and the ``case2`` data block corresponds to processing multiple records. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the input file without a group ID is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - SETUP_FIXED=work/input.txt
    -
    -
    -
  * - DATA
    - ID
    - COUNTER
    - MESSAGE
  * -
    - 半角
    - 数値
    - 半角
  * -
    - 5
    - 5
    - 10
  * -
    - 10001
    - 10
    - hello

An example of the input file with a group ID is shown below. Even with the same file path, data blocks with different group IDs are treated as separate data blocks.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - SETUP_FIXED[case2]=work/input.txt
    -
    -
    -
  * - DATA
    - ID
    - COUNTER
    - MESSAGE
  * -
    - 半角
    - 数値
    - 半角
  * -
    - 5
    - 5
    - 10
  * -
    - 20001
    - 30
    - morning
  * -
    - 20002
    - 40
    - evening

.. rubric:: For YAML format

Write the entry without a group ID and the entry with a group ID side by side in the same ``setup_files:`` list.

.. code-block:: yaml

  setup_files:
    - path: work/input.txt
      type: fixed
      records:
        - record_type: DATA
          fields:
            - {name: ID,      type: 半角, length: 5}
            - {name: COUNTER, type: 数値, length: 5}
            - {name: MESSAGE, type: 半角, length: 10}
          rows:
            - ["10001", "10", "hello"]
    - group_id: case2
      path: work/input.txt
      type: fixed
      records:
        - record_type: DATA
          fields:
            - {name: ID,      type: 半角, length: 5}
            - {name: COUNTER, type: 数値, length: 5}
            - {name: MESSAGE, type: 半角, length: 10}
          rows:
            - ["20001", "30", "morning"]
            - ["20002", "40", "evening"]

Write an empty file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example represents an empty file of 0 bytes. Write it as a data block that has no record definition. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

Following the "SETUP_FIXED=input/empty.dat" row, write only the directive row "text-encoding | MS932", and write nothing from the record definition onward.

.. rubric:: For YAML format

Write an empty array in ``records:``.

.. code-block:: yaml

  setup_files:
    - path: input/empty.dat
      type: fixed
      directives:
        text-encoding: MS932
      records: []

.. _testdata_examples-messaging_data:

Write messaging data
--------------------------------------------------
Examples of test data for request messages and response messages are shown for each purpose. For the notation specifications, see :ref:`Write messaging data <testdata_notation-messaging_data>`.

Write request messages and response messages
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example writes, for a test of receiving synchronous message, the request message to be received and the expected values of the response message to it. The identifiers of the ``MESSAGE`` data type are fixed: use ``setUpMessages`` for request messages and ``expectedMessages`` for the expected values of response messages. Add directives and the framework control header that are common to the entire message to the request message. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the request message is shown below. The first element of the message body is a label column, and by convention ``no`` is written in the field name row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,30,30,30

  * - MESSAGE=setUpMessages
    -
    -
    -
  * - text-encoding
    - Windows-31J
    -
    -
  * - requestId
    - hoge
    -
    -
  * - userId
    - moge
    -
    -
  * - no
    - User name
    - Remarks
    - FILLER
  * -
    - 全角
    - 全角
    - 半角
  * -
    - 50
    - 200
    - 252
  * - 1
    - 電文太郎
    - 特筆なし
    -
  * - 2
    -
    - ユーザ名が空欄なのでエラーが発生します。
    -

Write the expected values of the response message in the same format.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,30,30,30

  * - MESSAGE=expectedMessages
    -
    -
    -
  * - no
    - Result code
    - Member ID
    - FILLER
  * -
    - 半角
    - 半角
    - 半角
  * -
    - 2
    - 10
    - 490
  * - 1
    - 00
    - 1234567890
    -
  * - 2
    - 01
    -
    -

.. rubric:: For YAML format

Write an entry for each message under ``messages:``, the directives in ``directives:``, and the framework control header in ``fw_header:``. Do not place a label column like that of Excel format in ``rows:``.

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
            - {name: FILLER,    type: 半角, length: 252}
          rows:
            - ["電文太郎", "特筆なし", ""]
            - ["", "ユーザ名が空欄なのでエラーが発生します。", ""]
    - id: expectedMessages
      records:
        - record_type: default
          fields:
            - {name: Result code, type: 半角, length: 2}
            - {name: Member ID,   type: 半角, length: 10}
            - {name: FILLER,      type: 半角, length: 490}
          rows:
            - ["00", "1234567890", ""]
            - ["01", "", ""]

Write JSON and XML messages
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example writes JSON and XML messages for a test of receiving synchronous message. Unlike fixed-length messages, the message length changes for each test shot, so specify ``"-"`` for the field length of the message body. If writing the message in one field reduces readability, split the message into multiple fields (any field names can be used). Examples are shown for both Excel format and YAML format.

.. important::

  When using JSON or XML, specify the ``file-type`` directive to assert the entire message as a string. For the reason and the differences in assertion methods depending on the value of ``file-type``, see :ref:`Write messaging data <testdata_notation-messaging_data>`.

.. rubric:: For Excel format

An example of the request message is shown below. In the field length row, write ``-`` for each field.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,30,30,30

  * - MESSAGE=setUpMessages
    -
    -
    -
  * - text-encoding
    - UTF-8
    -
    -
  * - file-type
    - XML
    -
    -
  * - requestId
    - RM11AD0102
    -
    -
  * - no
    - XML1
    - XML2
    - XML3
  * -
    - 全半角
    - 全半角
    - 全半角
  * -
    - ``-``
    - ``-``
    - ``-``
  * - 1
    - ``<?xml version="1.0" encoding="UTF-8"?><request>``
    - ``<userId>0000000101</userId><userName>電文太郎</userName>``
    - ``</request>``

Write the expected values of the response message in the same format.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,30,30,30

  * - MESSAGE=expectedMessages
    -
    -
    -
  * - text-encoding
    - UTF-8
    -
    -
  * - file-type
    - XML
    -
    -
  * - no
    - XML1
    - XML2
    - XML3
  * -
    - 全半角
    - 全半角
    - 全半角
  * -
    - ``-``
    - ``-``
    - ``-``
  * - 1
    - ``<?xml version="1.0" encoding="UTF-8"?><response>``
    - ``<statusCode>200</statusCode><userId>0000000101</userId>``
    - ``</response>``

.. tip::

  In a field whose field length is ``"-"``, line breaks contained in the value and the whitespace before and after them are removed. A long message can be wrapped for readability with line breaks within the cell (Alt+Enter). Because the table above cannot show line breaks within a cell, it is shown packed into one line.

.. rubric:: For YAML format

Write ``"-"`` as a string for ``length``. Without quotes, it has a meaning in YAML syntax, so always enclose it in double quotes.

.. code-block:: yaml

  messages:
    - id: setUpMessages
      directives:
        text-encoding: UTF-8
        file-type: XML
      fw_header:
        requestId: RM11AD0102
      records:
        - record_type: default
          fields:
            - {name: XML1, type: 全半角, length: "-"}
            - {name: XML2, type: 全半角, length: "-"}
            - {name: XML3, type: 全半角, length: "-"}
          rows:
            - ["<?xml version=\"1.0\" encoding=\"UTF-8\"?><request>",
               "<userId>0000000101</userId><userName>電文太郎</userName>",
               "</request>"]
    - id: expectedMessages
      directives:
        text-encoding: UTF-8
        file-type: XML
      records:
        - record_type: default
          fields:
            - {name: XML1, type: 全半角, length: "-"}
            - {name: XML2, type: 全半角, length: "-"}
            - {name: XML3, type: 全半角, length: "-"}
          rows:
            - ["<?xml version=\"1.0\" encoding=\"UTF-8\"?><response>",
               "<statusCode>200</statusCode><userId>0000000101</userId>",
               "</response>"]

Write the expected values of request messages for sending synchronous message
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example verifies, in a request unit test of a Nablarch batch application, that the header of the request message sent is as expected. The group ID written in the ``expectedMessage`` column of the test shot list is associated with the data block of the expected values of the request message. Examples are shown for both Excel format and YAML format.

.. important::

  Make the number of data records in the request message header and the request message body the same.

.. rubric:: For Excel format

For an example of the test shot list, see :ref:`Write the test shot list (testShots) <testdata_examples-test_shots>`. An example of the expected values of the request message header is shown below. The value in the half-width square brackets is the group ID, and the value to the right of ``=`` is the request ID. The request ID is used to resolve the format definition file.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 20,80

  * - EXPECTED_REQUEST_HEADER_MESSAGES[case1]=RM21AA0104_01
    -
  * - text-encoding
    - ms932
  * - no
    - requestId
  * -
    - 半角
  * -
    - 20
  * - 1
    - RM21AA0104_01

.. rubric:: For YAML format

In the entry of ``expected_request_header_messages:``, write ``group_id:`` and the request ID (``id:``). The value of ``group_id:`` corresponds to the ``expectedMessage`` column of the test shot list. ``record_type:`` takes the first element of the field name row in Excel format as is. For the four data types used for sending synchronous message, the written value becomes the record type as is, so write ``"no"`` to match Excel format, in which ``no`` is written by convention (see :ref:`Write messaging data <testdata_notation-messaging_data>`).

.. code-block:: yaml

  expected_request_header_messages:
    - group_id: case1
      id: RM21AA0104_01
      directives:
        text-encoding: ms932
      records:
        - record_type: "no"
          fields:
            - {name: requestId, type: 半角, length: 20}
          rows:
            - ["RM21AA0104_01"]

.. _testdata_examples-send_sync_response:

Place response messages for sending synchronous message
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example places, in a subfunction unit test of sending synchronous message, the response message returned by the mockup class in a fixed location for each request ID. The location is the base directory set with the key ``sendSyncTestData`` in the component configuration file. Under it, place a data container with the same name as the request ID, and write the data block of the response message in the data section named ``message`` in that container. Here, using the response message body as an example, examples are shown for both Excel format and YAML format.

.. important::

  Values for failure tests using ``errorMode:`` can be written only in data blocks of response messages (``RESPONSE_HEADER_MESSAGES`` and ``RESPONSE_BODY_MESSAGES``). The expected values of request messages do not trigger failures. Write the value in both the header and the body of the response message.

.. rubric:: For Excel format

Write it in the ``message`` sheet of ``REQ001.xls`` under ``sendSyncTestData``. The value to the right of ``=`` is the request ID. The first column is a label column, and by convention ``no`` is written in the field name row. This value becomes the record type as is. In the data rows, write serial numbers that match the sending order.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,30,30,30

  * - RESPONSE_BODY_MESSAGES=REQ001
    -
    -
    -
  * - no
    - errorMode
    - field1
    - field2
  * -
    - 半角
    - 半角
    - 半角
  * -
    - 10
    - 10
    - 10
  * - 1
    -
    - value1
    - value2
  * - 2
    -
    - value3
    - value4

.. rubric:: For YAML format

Write it in ``REQ001/message.yaml`` under ``sendSyncTestData`` as an entry of ``response_body_messages:``. Write the request ID in ``id:``. No field corresponding to the label column of Excel format is placed, and the serial numbers are assigned automatically from the order in which ``rows:`` are written.

.. code-block:: yaml

  response_body_messages:
    - id: REQ001
      records:
        - record_type: "no"
          fields:
            - {name: errorMode, type: 半角, length: 10}
            - {name: field1,    type: 半角, length: 10}
            - {name: field2,    type: 半角, length: 10}
          rows:
            - ["", "value1", "value2"]
            - ["", "value3", "value4"]

Write the expected values of request messages for sending asynchronous message
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example verifies, in a request unit test of sending asynchronous message, that the request message sent is as expected. Because there is no response message, ``responseMessage`` of the test shot list and the data blocks of response messages (``RESPONSE_HEADER_MESSAGES`` and ``RESPONSE_BODY_MESSAGES``) are not written. Add the ``messageRequestId`` column, which passes the request ID of the message, to the test shot list, and associate it with the expected values of the request message by the group ID written in ``expectedMessage``. Write the expected values of the request message for both the header and the body. For how to write them, see :ref:`Performing Request Unit Tests (Nablarch Batch Application) <request_unit_test_batch>`. Examples are shown for both Excel format and YAML format.

.. tip::

  For an error case test, add the ``errorCase`` column to the test shot list and write ``true``. Because no message is sent, do not write the expected values of the request message.

.. rubric:: For Excel format

The columns of the test shot list specific to sending asynchronous message are shown below. For an example of the entire test shot list, see :ref:`Write the test shot list (testShots) <testdata_examples-test_shots>`.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,45,45

  * - LIST_MAP=testShots
    -
    -
  * - no
    - messageRequestId
    - expectedMessage
  * - 1
    - RM11AC0301
    - case1

An example of the expected values of the request message header is shown below. The value in the half-width square brackets is the group ID, and the value to the right of ``=`` is the request ID.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,45,45

  * - EXPECTED_REQUEST_HEADER_MESSAGES[case1]=RM11AC0301
    -
    -
  * - text-encoding
    - ms932
    -
  * - no
    - requestId
    - userId
  * -
    - 半角
    - 半角
  * -
    - 20
    - 20
  * - 1
    - RM11AC0301
    - batch_user

Write the expected values of the request message body with the same group ID and request ID.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,45,45

  * - EXPECTED_REQUEST_BODY_MESSAGES[case1]=RM11AC0301
    -
    -
  * - no
    - Member ID
    - Member name
  * -
    - 半角
    - 全角
  * -
    - 10
    - 50
  * - 1
    - 1234567890
    - 電文太郎

.. rubric:: For YAML format

Write the test shot list in the ``id: testShots`` entry of ``list_maps:``, and the expected values of the request message in the entries of ``expected_request_header_messages:`` and ``expected_request_body_messages:``. The value of ``group_id:`` corresponds to the ``expectedMessage`` column of the test shot list.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          messageRequestId: "RM11AC0301"
          expectedMessage: "case1"

  expected_request_header_messages:
    - group_id: case1
      id: RM11AC0301
      directives:
        text-encoding: ms932
      records:
        - record_type: "no"
          fields:
            - {name: requestId, type: 半角, length: 20}
            - {name: userId,    type: 半角, length: 20}
          rows:
            - ["RM11AC0301", "batch_user"]

  expected_request_body_messages:
    - group_id: case1
      id: RM11AC0301
      records:
        - record_type: "no"
          fields:
            - {name: Member ID,   type: 半角, length: 10}
            - {name: Member name, type: 全角, length: 50}
          rows:
            - ["1234567890", "電文太郎"]

Omit the status code
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example does not provide a status code column in the response message in a test of HTTP send message. If there is no such column, the default value ``"200"`` is used at run time. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the response message body is shown below. The value to the right of ``=`` is the request ID.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 20,80

  * - RESPONSE_BODY_MESSAGES=REQ001
    -
  * - no
    - body
  * -
    - 半角
  * -
    - 10
  * - 1
    - RESULT_OK

.. rubric:: For YAML format

In the entry of ``response_body_messages:``, write the request ID (``id:``) and the response message body.

.. code-block:: yaml

  response_body_messages:
    - id: REQ001
      records:
        - record_type: "no"
          fields:
            - {name: body, type: 半角, length: 10}
          rows:
            - ["RESULT_OK"]

.. _testdata_examples-special_notation:

Write special values such as null, empty strings, and line breaks
------------------------------------------------------------------------
Examples of values that use special notations are shown below. For the notation specifications, see :ref:`Write special values such as null, empty strings, and line breaks <testdata_notation-special_notation>`.

Write dates, the system date and time, and NULL
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example writes dates, timestamps, NULL, and the system date and time in the expected values of the schedule table (``SCHEDULE``). ``${systemTime}`` is converted into the system date and time, ``${updateTime}``, as its alias, is converted in the same way, and ``${setUpTime}`` is converted into the fixed value written in the component configuration file. Examples are shown for both Excel format and YAML format.

.. important::

  For the expected value of a ``java.sql.Timestamp`` column, append ``.0`` to the end, as with ``CREATED_AT`` in this example.

.. rubric:: For Excel format

An example of the expected values is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,25,30,35

  * - EXPECTED_TABLE=SCHEDULE
    -
    -
    -
  * - ID
    - EVENT_NAME
    - START_DATE
    - CREATED_AT
  * - 1
    - Meeting
    - 2024-01-15
    - 2024-01-01 09:00:00.0
  * - 2
    - NULL test
    - NULL
    - NULL
  * - 3
    - System time
    - ${systemTime}
    - ${systemTime}
  * - 4
    - Update time
    - ${updateTime}
    - ${setUpTime}

.. rubric:: For YAML format

Write NULL as an unquoted ``null``. Enclose special notations such as ``${systemTime}`` in double quotes like other values.

.. code-block:: yaml

  expected_tables:
    - table: SCHEDULE
      rows:
        - ID: "1"
          EVENT_NAME: "Meeting"
          START_DATE: "2024-01-15"
          CREATED_AT: "2024-01-01 09:00:00.0"
        - ID: "2"
          EVENT_NAME: "NULL test"
          START_DATE: null
          CREATED_AT: null
        - ID: "3"
          EVENT_NAME: "System time"
          START_DATE: "${systemTime}"
          CREATED_AT: "${systemTime}"
        - ID: "4"
          EVENT_NAME: "Update time"
          START_DATE: "${updateTime}"
          CREATED_AT: "${setUpTime}"

Write empty strings and line breaks
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example writes values that contain empty strings and line breaks in the expected values of the note table (``NOTE``). It also shows an example of writing a record in which all fields are empty strings in a variable-length file. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the expected values is shown below. Write an empty string as an empty cell. Enter CR as ``\r`` (two characters: a backslash and ``r``).

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 15,25,60

  * - EXPECTED_TABLE=NOTE
    -
    -
  * - ID
    - TITLE
    - BODY
  * - 1
    -
    - Line 1\\rLine 2
  * - 2
    - No notes
    -

To represent LF, insert a line break within the cell (Alt+Enter). Because a line break within a cell cannot be shown in the table, it is not included in the example above.

For a record in which all fields are empty strings, write ``""`` in any one of the fields. This is because a row in which all cells are empty is skipped and does not become a record.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 25,25,25,25

  * - SETUP_VARIABLE=input/data.csv
    -
    -
    -
  * - field-separator
    - ,
    -
    -
  * - DATA
    - USER_ID
    - USER_NAME
    - AMOUNT
  * -
    - 半角
    - 全角
    - 半角
  * -
    - 001
    - 山田太郎
    - 5000
  * -
    - ``""``
    -
    -

The file written from this test data has ``001,山田太郎,5000`` followed by a ``,,`` row that consists only of separators, not an empty line. A line with nothing written occurs only for a file with a single field.

.. rubric:: For YAML format

Write an empty string as ``""``, CR as ``"\r"``, and LF as ``"\n"``. In YAML, the parser converts these into actual control characters, so the two-character notation used in Excel format is not used.

.. code-block:: yaml

  expected_tables:
    - table: NOTE
      rows:
        - ID: "1"
          TITLE: ""
          BODY: "Line 1\rLine 2"
        - ID: "2"
          TITLE: "No notes"
          BODY: ""

LF, which requires a line break within the cell in Excel format, can be written like any other value in YAML format.

.. code-block:: yaml

  expected_tables:
    - table: NOTE
      rows:
        - ID: "3"
          TITLE: ""
          BODY: "Line 1\nLine 2"

For a record in which all fields are empty strings, set all values in ``rows:`` to ``""``. Unlike Excel format, the row is not skipped.

.. code-block:: yaml

  setup_files:
    - path: input/data.csv
      type: variable
      directives:
        field-separator: ","
      records:
        - record_type: DATA
          fields:
            - {name: USER_ID,   type: 半角}
            - {name: USER_NAME, type: 全角}
            - {name: AMOUNT,    type: 半角}
          rows:
            - ["001", "山田太郎", "5000"]
            - ["", "", ""]

As in Excel format, the file written has a ``,,`` row.

Write spaces and double quotes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example writes a single half-width space and a single double quote in the expected values of the item table (``ITEM``). It makes it possible to distinguish in the test data whether a value is blank or a half-width space. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the expected values is shown below. When a value is enclosed in double quotes, only the outer layer is removed.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 20,40,40

  * - EXPECTED_TABLE=ITEM
    -
    -
  * - ID
    - NAME
    - MEMO
  * - 1
    - ``" "``
    - ``"""``

.. rubric:: For YAML format

Write a single half-width space as ``" "``, and a single double quote as ``"\""`` or ``'"'``.

.. code-block:: yaml

  expected_tables:
    - table: ITEM
      rows:
        - ID: "1"
          NAME: " "
          MEMO: "\""

Write binary data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example writes binary data in the BLOB column of the file table (``FILE_TABLE``). There are two methods: writing the value directly and reading the content of another file. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the preparation data is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 30,70

  * - SETUP_TABLE=FILE_TABLE
    -
  * - FILE_ID
    - FILE_DATA
  * - 001
    - CAFEBABE
  * - 002
    - ${binaryFile:testdata.bin}

Write the value of a binary column as a hexadecimal string without ``0x``. Specify ``${binaryFile:path}`` as a path relative to the directory where the data container is located (the same applies to YAML format).

.. rubric:: For YAML format

In ``rows:`` of ``setup_tables:``, write the same values as in Excel format enclosed in double quotes.

.. code-block:: yaml

  setup_tables:
    - table: FILE_TABLE
      rows:
        - FILE_ID: "001"
          FILE_DATA: "CAFEBABE"
        - FILE_ID: "002"
          FILE_DATA: "${binaryFile:testdata.bin}"

Write amplified strings
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example uses ``${character type,number of characters}`` to generate values that fill the maximum number of digits in the preparation data of the member table (``MEMBER``). When the value itself has no meaning and only the number of digits needs to be satisfied, there is no need to line up actual characters. It can also be used for part of a string, as in ``${半角数字,3}-${半角数字,4}``. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the preparation data is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 20,30,25,25

  * - SETUP_TABLE=MEMBER
    -
    -
    -
  * - MEMBER_ID
    - NAME
    - PROFILE
    - ZIP_CODE
  * - 0000000101
    - ${全角漢字,5}
    - ${半角英字,10}
    - ${半角数字,3}-${半角数字,4}

.. rubric:: For YAML format

In ``rows:`` of ``setup_tables:``, write the same values as in Excel format enclosed in double quotes.

.. code-block:: yaml

  setup_tables:
    - table: MEMBER
      rows:
        - MEMBER_ID: "0000000101"
          NAME: "${全角漢字,5}"
          PROFILE: "${半角英字,10}"
          ZIP_CODE: "${半角数字,3}-${半角数字,4}"

Specify an upload file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example specifies, in a request unit test of a file upload screen, an image file placed in advance with ``${attach:file path}``. Write it in a value of the request parameters (``requestParams``). Write the file path as a path relative to the current directory at test execution (the project root directory). Examples are shown for both Excel format and YAML format.

When uploading a fixed-length file or a CSV file, you can write the content of the file in the test data instead of placing the file. For details, see :ref:`Prepare upload files <request_unit_test_web-upload_file>`.

.. rubric:: For Excel format

An example of the request parameters is shown below. ``uploadFile`` is the ``name`` attribute of the ``input`` tag on the screen.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 10,25,65

  * - LIST_MAP=requestParams
    -
    -
  * - [no]
    - memberId
    - uploadFile
  * - 1
    - 0000000101
    - ${attach:src/test/resources/upload/member_photo.png}

.. rubric:: For YAML format

In the ``id: requestParams`` entry of ``list_maps:``, write the same values as in Excel format enclosed in double quotes.

.. code-block:: yaml

  list_maps:
    - id: requestParams
      rows:
        - "[no]": "1"
          memberId: "0000000101"
          uploadFile: "${attach:src/test/resources/upload/member_photo.png}"

.. _testdata_examples-comment_and_marker:

Handle comments, marker columns, and empty entries
--------------------------------------------------------
Examples of notations that leave supplementary information in test data and of entries that are excluded from reading are shown below. For the notation specifications, see :ref:`Handle comments, marker columns, and empty entries <testdata_notation-comment_and_marker>`.

Write comments and marker columns
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example leaves supplementary information for readers of the test data with comments and marker columns. Both are excluded from reading, so they do not affect the actual data. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the preparation data is shown below. A row whose first element starts with ``//`` is skipped entirely. If an element other than the first element of a row starts with ``//``, that element and the following elements are discarded. ``[no]`` and ``[desc]``, enclosed in half-width square brackets, are marker columns and are excluded from registration in the database.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 22,20,15,20,23

  * - SETUP_TABLE=TEST_TABLE
    -
    -
    -
    -
  * - // This row is a comment
    -
    -
    -
    -
  * - [no]
    - PK_COL1
    - PK_COL2
    - NUMBER_COL
    - [desc]
  * - 1
    - 0000000001
    - AB
    - 100
    - Test 1
  * - // This row is also skipped
    -
    -
    -
    -
  * - 2
    - 0000000002
    - CD
    - 200
    - Test 2

.. rubric:: For YAML format

Write comments with the standard YAML ``#``. They can be written either at the beginning or at the end of a line. Enclose the keys of marker columns in double quotes to avoid conflicts with the YAML array syntax.

.. code-block:: yaml

  setup_tables:
    - table: TEST_TABLE
      rows:
        # This row is a comment
        - "[no]": "1"
          PK_COL1: "0000000001"
          PK_COL2: "AB"
          NUMBER_COL: "100"  # Numeric column
          "[desc]": "Test 1"
        - "[no]": "2"
          PK_COL1: "0000000002"
          PK_COL2: "CD"
          NUMBER_COL: "200"
          "[desc]": "Test 2"

Write empty entries
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This example inserts blank rows to make the test data easier to read. Entries in which all elements are empty are skipped, so inserting blank rows as data separators does not change the result. Examples are shown for both Excel format and YAML format.

.. rubric:: For Excel format

An example of the preparation data is shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 30,70

  * - SETUP_TABLE=USER
    -
  * - USER_ID
    - NAME
  * - 001
    - Taro Yamada
  * -
    -
  * - 002
    - Hanako Suzuki

.. rubric:: For YAML format

In YAML format, there is little occasion to write empty entries in ``rows:``. Blank lines inserted as separators are ignored by the YAML syntax.

.. code-block:: yaml

  setup_tables:
    - table: USER
      rows:
        - USER_ID: "001"
          NAME: "Taro Yamada"

        - USER_ID: "002"
          NAME: "Hanako Suzuki"
