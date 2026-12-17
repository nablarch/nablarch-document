.. _component_unit_test:

Component Unit Test (Action Class and Component Class)
============================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

The component unit test is a class unit test that targets Action classes and Component classes. The testing framework provides the insertion of preparation data, the checking of results, and the transaction control that are needed for testing a class that uses the database.

Create the test class by injecting :java:extdoc:`DbAccessTestSupport <nablarch.test.core.db.DbAccessTestSupport>`. Describe the preparation data and expected values in the test data, and write only the test logic in the test class.

The main classes and resources covered on this page are shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,45,25

  * - Name
    - Role
    - Creation unit
  * - Test class
    - Implements the test logic.
    - Create one per class to be tested.
  * - Test data
    - Describes the preparation data to be stored in tables and the expected values.
    - Create one per test class.
  * - Class to be tested
    - The class that is tested.
    - \-
  * - ``DbAccessTestSupport``
    - Provides the functions needed for tests that use the database, such as inserting preparation data and checking update results. It also starts and ends the database transaction before and after the execution of each test method.
    - \-

The targets checked in the component unit test are divided into the following four. Depending on which one applies, the way to build the test method and the method used to check the results change.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 55,45

  * - Target to be checked
    - Examples of applicable processes
  * - Return value (database search results)
    - Search processes
  * - Return value (other than database search results)
    - Calculation processes, judgment processes
  * - State of the database after the process ends
    - Insert processes, update processes, delete processes
  * - Message ID
    - Error processes

One method to be tested may fall under more than one target. For example, if a registration process also checks the error for duplicate registration, it falls under both "State of the database after the process ends" and "Message ID".

How to use
--------------------------------------------------

The component unit test proceeds as follows: create a test class and test data, and then run the test with JUnit. To change the default values used when columns are omitted in the test data, configure them in advance according to :ref:`Change the default values of omitted table columns <testdata_setting-column_default_values>`.

Create a test class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Create the test class so that it satisfies the following conditions.

* The package is the same as that of the class to be tested.
* The class name is ``<class name to be tested>Test``.
* Set :java:extdoc:`DbAccessTest <nablarch.test.junit5.extension.db.DbAccessTest>` on the test class, and declare a field of type :java:extdoc:`DbAccessTestSupport <nablarch.test.core.db.DbAccessTestSupport>`.

When the class to be tested is ``UserComponent``, the test class is as follows.

.. code-block:: java

  package nablarch.sample.management.user;   // Same package as the class to be tested

  import nablarch.test.core.db.DbAccessTestSupport;
  import nablarch.test.junit5.extension.db.DbAccessTest;

  import org.junit.jupiter.api.Test;

  @DbAccessTest
  class UserComponentTest {
      DbAccessTestSupport support;

      // Omitted
  }

When ``DbAccessTestSupport`` is injected, a database transaction is started before each test method is executed and ended after it is executed. There is no need to start or end transactions in the test class.

To also use transactions other than the default transaction, settings are required in the component configuration file and environment configuration file for testing (:ref:`Use transactions other than the default <component_unit_test_setting-db_transaction>`).

Perform common processing before and after tests
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Implement common processing before and after test execution with JUnit annotations (``@BeforeEach``, ``@AfterEach``, ``@BeforeAll``, ``@AfterAll``).

.. code-block:: java

  @DbAccessTest
  class EmployeeDbAccessTest {
      DbAccessTestSupport support;

      @BeforeEach
      void setUp() {
          // Describe the processing to be performed before each test method is executed
      }
  }

Create a test method
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
How to build a test method differs depending on whether the test is a reference test or an update test. After showing the procedure for each, this section describes how to write things common to both: setting values in ``ThreadContext``, obtaining arguments and expected values from test data, running the same test repeatedly with different data, and using different data for each test shot.

Create a reference test
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
In a reference test, check the results of referencing the database with the following procedure.

1. Register the preparation data in the database.
2. Invoke the method of the class to be tested.
3. Check that the search results received as the return value are the expected values.

.. image:: images/component/select_sequence.png
  :scale: 100

.. code-block:: java

  @DbAccessTest
  class EmployeeDbAccessTest {
      DbAccessTestSupport support;

      /** Check that all records registered in the employee table can be retrieved. */
      @Test
      void testSelectAll() {
          // Register the preparation data in the database (the argument is the data section name)
          support.setUpDb("testSelectAll");

          // Invoke the method to be tested
          EmployeeDbAccess target = new EmployeeDbAccess();
          SqlResultSet actual = target.selectAll();

          // Check that the expected values described in the test data are equal to the actual values
          support.assertSqlResultSetEquals("Search all", "testSelectAll", "expected", actual);
      }
  }

Specify the message for assertion failure as the first argument, the data section name as the second argument, the ID of the expected values as the third argument, and the search results as the fourth argument. Describe the expected values as a ``LIST_MAP`` with the ID of the third argument, using the column names specified in the SELECT statement (or their aliases, if given) as the column names (:ref:`Write LIST_MAP data <testdata_notation-list_map>`).

Create an update test
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
In an update test, check the results of updating the database with the following procedure.

1. Register the preparation data in the database.
2. Invoke the method of the class to be tested.
3. Commit the transaction.
4. Check that the values in the database have been updated as expected.

.. important::

  Nablarch assumes that multiple types of transactions are used together. Therefore, when checking the contents of the database after executing the class to be tested, you must commit the transaction. If you do not commit, the test results are not checked correctly.

.. tip::

  There is no need to commit in a reference test.

.. image:: images/component/update_sequence.png
  :scale: 100

.. code-block:: java

  @DbAccessTest
  class EmployeeDbAccessTest {
      DbAccessTestSupport support;

      /** Check that expired employee data can be deleted. */
      @Test
      void testDeleteExpired() {
          // Register the preparation data in the database
          support.setUpDb("testDeleteExpired");

          // Invoke the method to be tested
          EmployeeDbAccess target = new EmployeeDbAccess();
          target.deleteExpired();

          // Commit the transaction
          support.commitTransactions();

          // Check that the state of the table is equal to the expected values described in the test data
          support.assertTableEquals("testDeleteExpired");
      }
  }

Set values in ThreadContext
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
In the component unit test, the class to be tested is invoked directly from the test class without going through handlers. Therefore, unlike when the application is running, no values are set in ``ThreadContext``. Values can be set by describing the values to be set in ``ThreadContext`` in the test data and calling ``setThreadContextValues``.

.. code-block:: java

  @Test
  void testInsert() {
      // Set values in ThreadContext (the arguments are the data section name and ID)
      support.setThreadContextValues("testInsert", "threadContext");

      // Omitted
  }

Describe the values to be set as a ``LIST_MAP`` (:ref:`Write LIST_MAP data <testdata_notation-list_map>`).

.. important::

  When registering or updating the database using the automatically configured items described in :ref:`Automatically configure a common value when executing SQL <database-common_bean>`, the request ID and user ID must be set in ``ThreadContext``. Set them before invoking the class to be tested.

Obtain arguments and expected values from test data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
To obtain the arguments of the method to be tested or the expected values for the return value from the test data, use ``getListMap``.

.. code-block:: java

  @Test
  void testGetName() {
      // Obtain values from the test data
      List<Map<String, String>> parameters = support.getListMap("testGetName", "parameters");
      Map<String, String> param = parameters.get(0);

      // Obtain the argument and the expected value
      String empNo = param.get("empNo");
      String expected = param.get("expected");

      // Invoke the method to be tested
      EmployeeComponent target = new EmployeeComponent();
      String actual = target.getName(empNo);

      // Check the result
      assertEquals(expected, actual);
  }

Run the same test method with different data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
If the test loops over the data obtained with ``getListMap``, test shots can be added just by adding test data.

.. code-block:: java

  @Test
  void testSelectByPk() {
      support.setUpDb("testSelectByPk");

      List<Map<String, String>> parameters = support.getListMap("testSelectByPk", "parameters");

      for (Map<String, String> param : parameters) {
          // Obtain the argument and the ID of the expected values
          String empNo = param.get("empNo");
          String expectedDataId = param.get("expectedDataId");

          EmployeeComponent target = new EmployeeComponent();
          SqlResultSet actual = target.selectByPk(empNo);

          support.assertSqlResultSetEquals("Search by primary key", "testSelectByPk", expectedDataId, actual);
      }
  }

.. important::

  When looping an update test, call ``setUpDb`` inside the loop. Otherwise, the success or failure of the test depends on the order of the data.

Use different data for each test shot
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
When data for multiple test shots is mixed in one data section, call the overloaded methods that take a group ID as an argument. Only the data with the specified group ID is processed.

.. code-block:: java

  // Register only the preparation data whose group ID is "case_001"
  support.setUpDb("testUpdate", "case_001");

  // Check only the expected values whose group ID is "case_001"
  support.assertTableEquals("Update employee", "testUpdate", "case_001");

For how to describe group IDs, see :ref:`Selecting data by group ID <testdata_notation-group_id>`.

Create test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Follow :ref:`How to Write Test Data <testdata_notation>` for the location and notation of test data. Describe the preparation data and expected values according to :ref:`Write table data <testdata_notation-table_data>`, and the preparation data common to the entire test class according to :ref:`Consolidate common preparation data <testdata_notation-setupdb>`. For examples, see :ref:`Test Data Examples <testdata_examples>`.

In the expected values, describe not only the items set by the application but also the automatically configured items described in :ref:`Automatically configure a common value when executing SQL <database-common_bean>`.

If the registration process uses table numbering, also prepare the preparation data for the numbering table. Otherwise, the numbered values are not fixed and the insertion results cannot be checked.

Static master data such as message data and code master is assumed to have been inserted in advance with data managed by the project. Do not create it individually as test data.

When preparation data is registered in tables with foreign keys, deletion and registration are performed based on the parent-child relationships of the tables. For details, see :ref:`Master Data Recovery Function <master_data_restore>`.

Read test data in a directory different from the test code
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To read test data in a directory different from the test code, obtain the implementation class of :java:extdoc:`TestDataParser <nablarch.test.core.reader.TestDataParser>` from the system repository and use it directly. Specify the directory as the first argument, ``<data container name>/<data section name>`` as the second argument, and the ID of the data block as the third argument. In Excel format, the ``<data section name>`` sheet of ``<directory>/<data container name>.xls`` (or ``.xlsx``) is read; in YAML format, ``<directory>/<data container name>/<data section name>.yaml`` is read.

.. code-block:: java

  TestDataParser parser = (TestDataParser) SystemRepository.getObject("testDataParser");
  List<Map<String, String>> list = parser.getListMap("/test/data/common", "CommonTestData/employees", "params");

Run the test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Run it in the same way as a normal JUnit test.

Check the test results
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The method to be used depends on the target to be checked.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,60

  * - Target to be checked
    - Method to be used
  * - Return value (database search results)
    - ``assertSqlResultSetEquals``, ``assertSqlRowEquals``
  * - Return value (other than database search results)
    - JUnit's ``assertEquals`` or similar
  * - State of the database after the process ends
    - ``assertTableEquals``
  * - Message ID
    - JUnit's ``assertEquals`` or similar

To check a message ID, catch the exception that is expected to occur and compare its message ID with the expected value.

.. code-block:: java

  @Test
  void testRegisterUserDuplicated() {
      // Omitted

      try {
          target.registerUser(sysAcct, users, grpSysAcct);
          fail();   // The test fails if no exception occurs
      } catch (ApplicationException e) {
          assertEquals(expectedMessageId, e.getMessages().get(0).getMessageId());
      }
  }

.. important::

  Catch the exception that is expected to occur, and do not use a higher-level exception class such as ``RuntimeException``. Otherwise, you cannot detect errors where the message ID is correct but the exception itself is wrong.

Checking with ``assertSqlResultSetEquals`` has the following characteristics.

* All column names (aliases) specified in the SELECT statement are compared. Specific columns cannot be excluded from the comparison.
* Results whose records are in a different order are not regarded as equal. This is because the columns specified in the SELECT statement do not necessarily include the primary key, so the records cannot be sorted for comparison. In addition, ORDER BY is specified in most SELECT statements, so the order itself is a target to be checked.
