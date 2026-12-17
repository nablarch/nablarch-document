.. _deal_unit_test_batch:

Subfunction Unit Test (Nablarch Batch Application)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

The subfunction unit test of a Nablarch batch application runs the multiple batch processes that make up one subfunction in sequence within one test method, and verifies that the subfunction as a whole is processed as expected.

The testing framework provides a function that starts batches with the same mechanism as the request unit test. By calling this function consecutively within one test method, the test becomes a test per subfunction.

How to use
--------------------------------------------------

How to run the test is the same as in :ref:`Request Unit Test (Nablarch Batch Application) <request_unit_test_batch>`. Follow :ref:`How to Write Test Data <testdata_notation>` for the location and notation of test data. Complete the component configuration in advance according to :ref:`Request Unit Test Settings (Nablarch Batch Application) <request_unit_test_setting_batch>`. This section describes, in order, how to create the test class, how to create test methods, and how to create test data.

Create a test class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Create the test class so that it satisfies the following conditions.

* The package is the package of the subfunction to be tested.
* The class name is ``<subfunction ID>Test``.
* Set :java:extdoc:`BatchRequestTest <nablarch.test.junit5.extension.batch.BatchRequestTest>` on the test class, and declare a field of type :java:extdoc:`BatchRequestTestSupport <nablarch.test.core.batch.BatchRequestTestSupport>`.

When the subfunction ID is ``B21AC01``, the test class is as follows.

.. code-block:: java

  package nablarch.sample.ss21AC01;

  import nablarch.test.core.batch.BatchRequestTestSupport;
  import nablarch.test.junit5.extension.batch.BatchRequestTest;

  // Omitted

  @BatchRequestTest
  class B21AC01Test {
      BatchRequestTestSupport support;
  }

Create a test method
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Run one subfunction within one test method. When ``execute`` is called from the test method, the test shots described in the data section passed as the argument are executed in order from the top. Make the data section name the same as the test method name.

.. code-block:: java

  /** Test that ends normally */
  @Test
  void testSuccess() {
      support.execute("testSuccess");
  }

When the data is divided into multiple data sections, call ``execute`` once for each data section, passing each name as the argument. Each time ``execute`` is called, the common preparation data (:ref:`setUpDb data section <testdata_notation-setupdb>`) is re-inserted. Do not describe in ``setUpDb`` the tables that pass intermediate results of the subfunction.

.. code-block:: java

  package nablarch.sample.ss21AA01;

  import org.junit.jupiter.api.Test;
  import nablarch.test.core.batch.BatchRequestTestSupport;
  import nablarch.test.junit5.extension.batch.BatchRequestTest;

  // Omitted

  @BatchRequestTest
  class B21AA01Test {
      BatchRequestTestSupport support;

      @Test
      void testSuccess() {
          // Register the input file in the temporary table
          support.execute("testSuccess_fileInput");

          // Delete the user-related tables based on the information in the temporary table
          support.execute("testSuccess_userDelete");

          // Output the results to a file
          support.execute("testSuccess_fileOutput");
      }
  }

Create test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
As a rule, describe one test per data section. Arrange the multiple batch processes that make up one subfunction in order from the top in the test shot list of that data section. For the specifications of the columns that can be described in the test shot list, see :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`; for general examples for each processing architecture, see :ref:`Test Data Examples <testdata_examples>`. This section shows only the ways of writing specific to the subfunction unit test.

There are two exceptions to the rule. When there is a large amount of test data, or when one subfunction contains many processes, packing all the test data into one data section makes it hard to read. In this case, one test may be divided into multiple data sections. Conversely, for a very simple test with a small amount of data, multiple tests may be included in one data section.

The three ways of writing below are shown for both Excel format and YAML format.

* **Combine into one data section**

  * This is the way of writing according to the rule. A subfunction (subfunction ID ``B21AC01``) consisting of three processes, file input, user deletion, and file output, is described as three test shots in one data section. The test method calls ``execute`` only once, and the data section name is ``testSuccess``, the same as the test method name

* **Divide into multiple data sections**

  * This is the first exception. A subfunction with the same structure (subfunction ID ``B21AA01``) is divided by process into three data sections: ``testSuccess_fileInput``, ``testSuccess_userDelete``, and ``testSuccess_fileOutput``. The test method calls ``execute`` with each name as the argument

* **Include multiple tests in one data section**

  * This is the second exception. Two tests, normal input and the case with zero input records, are described in one data section. Test shot numbers are assigned in the form "test number - order within the subfunction", such as ``1-1``, ``1-2``, ``2-1``, and ``2-2``

The values written in the ``setUpTable``, ``setUpFile``, ``expectedTable``, and ``expectedFile`` columns are the group IDs of data blocks in the same data section. For ``setUpTable`` and ``expectedTable``, the data of data blocks without a group ID (the default group) is also used in addition to the data of the specified group ID. For ``setUpFile`` and ``expectedFile``, only the data of the specified group ID is used. ``default`` refers only to data blocks without a group ID. For how to describe group IDs, see :ref:`Selecting data by group ID <testdata_notation-group_id>`.

For a test shot with values in ``setUpTable`` or ``setUpFile``, the preparation data is inserted immediately before that test shot is executed. Even when multiple processes that make up a subfunction are arranged in one data section, insertion is performed for each test shot. Since ``SETUP_TABLE`` DELETEs all records in the target table before INSERTing, writing ``setUpTable`` in a test shot in the middle of the subfunction erases the results that previous test shots left in that table. Insert data into the tables that pass intermediate results of the subfunction only in the first test shot of the subfunction.

For a test shot whose ``expectedTable`` or ``expectedFile`` is blank, the table or file is not verified. The expected value columns differ among the three ways of writing shown below because each describes only the targets verified in its process.

For Excel format
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**Combine into one data section**

The sheet name is ``testSuccess``. Because there are many columns, they are shown divided into a first half and a second half. The ``no`` column in the second-half table is repeated to match the first half; in the actual sheet, place only one ``no`` column and write the columns of both halves continuously in a single row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 6,20,20,30,24

  * - LIST_MAP=testShots
    -
    -
    -
    -
  * - no
    - description
    - expectedStatusCode
    - diConfig
    - requestPath
  * - 1
    - File input
    - 0
    - ss21AC01/B21AC01.xml
    - fileInputBatch
  * - 2
    - User deletion
    - 0
    - ss21AC01/B21AC01.xml
    - userDeleteBatch
  * - 3
    - File output
    - 0
    - ss21AC01/B21AC01.xml
    - fileOutputBatch

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 6,12,18,16,26,22

  * - LIST_MAP=testShots
    -
    -
    -
    -
    -
  * - no
    - userId
    - setUpTable
    - setUpFile
    - expectedTable
    - expectedFile
  * - 1
    - test
    - default
    - default
    - default
    -
  * - 2
    - test
    -
    -
    - default
    -
  * - 3
    - test
    -
    -
    -
    - default

**Divide into multiple data sections**

Describe the data divided into three sheets. Each sheet has only the preparation data and expected value columns needed for its process. Describe the required columns ``no``, ``description``, ``expectedStatusCode``, ``diConfig``, ``requestPath``, and ``userId`` in every sheet.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 6,14,16,20,17,7,10,10

  * - LIST_MAP=testShots
    -
    -
    -
    -
    -
    -
    -
  * - no
    - description
    - expectedStatusCode
    - diConfig
    - requestPath
    - userId
    - setUpTable
    - setUpFile
  * - 1
    - File input
    - 0
    - ss21AA01/B21AA01.xml
    - fileInputBatch
    - test
    - default
    - default

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 6,14,16,20,16,7,15

  * - LIST_MAP=testShots
    -
    -
    -
    -
    -
    -
  * - no
    - description
    - expectedStatusCode
    - diConfig
    - requestPath
    - userId
    - expectedTable
  * - 1
    - User deletion
    - 0
    - ss21AA01/B21AA01.xml
    - userDeleteBatch
    - test
    - default

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 6,14,16,20,16,7,15

  * - LIST_MAP=testShots
    -
    -
    -
    -
    -
    -
  * - no
    - description
    - expectedStatusCode
    - diConfig
    - requestPath
    - userId
    - expectedFile
  * - 1
    - File output
    - 0
    - ss21AA01/B21AA01.xml
    - fileOutputBatch
    - test
    - default

**Include multiple tests in one data section**

The sheet name is ``testSuccess``. Because there are many columns, they are shown divided into a first half and a second half. The ``no`` column in the second-half table is repeated to match the first half; in the actual sheet, place only one ``no`` column and write the columns of both halves continuously in a single row.

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 8,24,18,28,22

  * - LIST_MAP=testShots
    -
    -
    -
    -
  * - no
    - description
    - expectedStatusCode
    - diConfig
    - requestPath
  * - 1-1
    - File input
    - 0
    - ss21AC01/B21AC01.xml
    - fileInputBatch
  * - 1-2
    - User deletion
    - 0
    - ss21AC01/B21AC01.xml
    - userDeleteBatch
  * - 2-1
    - File input (0 records)
    - 0
    - ss21AC01/B21AC01.xml
    - fileInputBatch
  * - 2-2
    - User deletion (0 records)
    - 0
    - ss21AC01/B21AC01.xml
    - userDeleteBatch

.. list-table::
  :class: white-space-normal
  :header-rows: 0
  :widths: 8,12,18,16,24,22

  * - LIST_MAP=testShots
    -
    -
    -
    -
    -
  * - no
    - userId
    - setUpTable
    - setUpFile
    - expectedTable
    - expectedFile
  * - 1-1
    - test
    - shot1
    - shot1
    -
    -
  * - 1-2
    - test
    -
    -
    - shot1
    -
  * - 2-1
    - test
    - shot2
    - shot2
    -
    -
  * - 2-2
    - test
    -
    -
    - shot2
    -

For YAML format
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
**Combine into one data section**

Describe the data in ``testSuccess.yaml`` placed in the directory with the same name as the test class. The file name is the same as the data section name. In this example, the data section name is the same as the test method name, so the file is ``testSuccess.yaml``.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "File input"
          expectedStatusCode: "0"
          diConfig: "ss21AC01/B21AC01.xml"
          requestPath: "fileInputBatch"
          userId: "test"
          setUpTable: "default"
          setUpFile: "default"
          expectedTable: "default"
          expectedFile: ""
        - no: "2"
          description: "User deletion"
          expectedStatusCode: "0"
          diConfig: "ss21AC01/B21AC01.xml"
          requestPath: "userDeleteBatch"
          userId: "test"
          setUpTable: ""
          setUpFile: ""
          expectedTable: "default"
          expectedFile: ""
        - no: "3"
          description: "File output"
          expectedStatusCode: "0"
          diConfig: "ss21AC01/B21AC01.xml"
          requestPath: "fileOutputBatch"
          userId: "test"
          setUpTable: ""
          setUpFile: ""
          expectedTable: ""
          expectedFile: "default"

**Divide into multiple data sections**

Place a file for each data section in the same directory.

.. code-block:: text

  src/test/java/nablarch/sample/ss21AA01/
    B21AA01Test/
      ├── testSuccess_fileInput.yaml
      ├── testSuccess_userDelete.yaml
      └── testSuccess_fileOutput.yaml

The contents of ``testSuccess_fileInput.yaml`` are shown below.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "File input"
          expectedStatusCode: "0"
          diConfig: "ss21AA01/B21AA01.xml"
          requestPath: "fileInputBatch"
          userId: "test"
          setUpTable: "default"
          setUpFile: "default"

The contents of ``testSuccess_userDelete.yaml`` are shown below.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "User deletion"
          expectedStatusCode: "0"
          diConfig: "ss21AA01/B21AA01.xml"
          requestPath: "userDeleteBatch"
          userId: "test"
          expectedTable: "default"

The contents of ``testSuccess_fileOutput.yaml`` are shown below.

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1"
          description: "File output"
          expectedStatusCode: "0"
          diConfig: "ss21AA01/B21AA01.xml"
          requestPath: "fileOutputBatch"
          userId: "test"
          expectedFile: "default"

**Include multiple tests in one data section**

The preparation data and expected values are distinguished by group ID (``shot1`` and ``shot2``).

.. code-block:: yaml

  list_maps:
    - id: testShots
      rows:
        - no: "1-1"
          description: "File input"
          expectedStatusCode: "0"
          diConfig: "ss21AC01/B21AC01.xml"
          requestPath: "fileInputBatch"
          userId: "test"
          setUpTable: "shot1"
          setUpFile: "shot1"
          expectedTable: ""
          expectedFile: ""
        - no: "1-2"
          description: "User deletion"
          expectedStatusCode: "0"
          diConfig: "ss21AC01/B21AC01.xml"
          requestPath: "userDeleteBatch"
          userId: "test"
          setUpTable: ""
          setUpFile: ""
          expectedTable: "shot1"
          expectedFile: ""
        - no: "2-1"
          description: "File input (0 records)"
          expectedStatusCode: "0"
          diConfig: "ss21AC01/B21AC01.xml"
          requestPath: "fileInputBatch"
          userId: "test"
          setUpTable: "shot2"
          setUpFile: "shot2"
          expectedTable: ""
          expectedFile: ""
        - no: "2-2"
          description: "User deletion (0 records)"
          expectedStatusCode: "0"
          diConfig: "ss21AC01/B21AC01.xml"
          requestPath: "userDeleteBatch"
          userId: "test"
          setUpTable: ""
          setUpFile: ""
          expectedTable: "shot2"
          expectedFile: ""
