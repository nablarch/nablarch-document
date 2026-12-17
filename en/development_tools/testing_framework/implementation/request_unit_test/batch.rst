.. _request_unit_test_batch:

Request Unit Test (Nablarch Batch Application)
======================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

A request unit test of a Nablarch batch application simulates the behavior when the batch is started from the command line. Sending asynchronous message, as a Nablarch batch application, is also tested as described on this page.

The testing framework starts the batch to be tested from a main class for testing. Write only the code that starts the test in the test class, and write the test shots to execute, preparation data, input files, and expected values in the test data.

Create a test class into which ``BatchRequestTestSupport`` is injected. This support class reads the test data and executes the test shots one by one. Nablarch Application Framework is started through the main class for testing, ``MainForRequestTesting``, and the application to be tested is executed. Preparation data insertion and test result checks are performed by ``DbAccessTestSupport`` for tables and by ``FileSupport`` for files.

.. image:: images/batch/request_test_components.png
  :scale: 100

.. tip::

  ``FileSupport`` is provided as a class separate from ``BatchRequestTestSupport`` because file operations are also required in tests other than those of Nablarch batch applications, such as file download tests.

Sending asynchronous message is a Nablarch batch application that gets the data to be sent from a table holding the data of the messages to be sent (hereinafter referred to as the temporary table) and sends the messages. The Action class that performs this processing is provided as part of Nablarch (see :ref:`Send message with asynchronous response (Sending asynchronous message) <mom_system_messaging-async_message_send>`). Therefore, the request unit test uses that Action class to check the following deliverables.

* The format definition file that defines the message layout
* The following three types of SQL statements

  * SELECT statement to get data whose status is "unsent" from the temporary table
  * UPDATE statement to update the status of the corresponding data to "processed" after the message is sent
  * UPDATE statement to update the status of the corresponding data to "send failure" when sending the message fails

Unlike other processing, sending asynchronous message does not undergo condition coverage tests or boundary value tests on the Action class.

The main classes and resources covered on this page are shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,45,25

  * - Name
    - Role
    - Creation unit
  * - Request unit test class
    - Implements the test logic.
    - Create one per class under test (Action).
  * - Test data
    - Contains the preparation data to be stored in tables, expected values, input files, and so on.
    - Create one per test class.
  * - ``BatchRequestTestSupport``
    - Provides the test preparation functions and various assertions required for request unit tests of Nablarch batch applications.
    - \-

How to use
--------------------------------------------------

A request unit test of a Nablarch batch application proceeds by creating a test class and test data and running the test with JUnit. Complete the component configuration in advance, according to :ref:`Request Unit Test Settings (Nablarch Batch Application) <request_unit_test_setting_batch>`.

Create a test class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Create the test class so that it meets the following conditions.

* The package is the same as that of the Action class under test.
* The class name is ``<Action class name>RequestTest``.
* Annotate the test class with :java:extdoc:`BatchRequestTest <nablarch.test.junit5.extension.batch.BatchRequestTest>` and declare a field of type :java:extdoc:`BatchRequestTestSupport <nablarch.test.core.batch.BatchRequestTestSupport>`.

If the Action class under test is ``nablarch.sample.ss21AA.RM21AA001Action``, the test class is as follows.

.. code-block:: java

  package nablarch.sample.ss21AA;

  import nablarch.test.core.batch.BatchRequestTestSupport;
  import nablarch.test.junit5.extension.batch.BatchRequestTest;

  @BatchRequestTest
  class RM21AA001ActionRequestTest {
      BatchRequestTestSupport support;

      // Omitted
  }

Create the test class for sending asynchronous message so that it meets the following conditions. Since the Action class under test is provided by Nablarch, only the way the package and class name are determined differs.

* The package is the package of the function to be tested.
* The class name is ``<request ID of the message>RequestTest``.
* Annotate the test class with :java:extdoc:`BatchRequestTest <nablarch.test.junit5.extension.batch.BatchRequestTest>` and declare a field of type :java:extdoc:`BatchRequestTestSupport <nablarch.test.core.batch.BatchRequestTestSupport>`.

If the package of the function to be tested is ``nablarch.sample.ss21AA`` and the request ID of the message is ``RM11AC0301``, the test class is as follows.

.. code-block:: java

  package nablarch.sample.ss21AA;

  import nablarch.test.core.batch.BatchRequestTestSupport;
  import nablarch.test.junit5.extension.batch.BatchRequestTest;

  @BatchRequestTest
  class RM11AC0301RequestTest {
      BatchRequestTestSupport support;

      // Omitted
  }

Create a test method
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
As a rule, create one test method per test shot. Since a Nablarch batch application handles multiple records at once, the test data tends to be relatively large. If multiple test shots are written in one test method, a large amount of test data is written in one data section, which reduces readability and maintainability.

However, consider writing multiple test shots together in one test method in either of the following cases.

* When the test shots are closely related and splitting the data section would reduce readability (for example, test shots for format checks of input files)
* When the test data is small and writing it in one data section does not affect readability or maintainability

In the test method, call the support class's ``execute`` method. Pass the name of the data section to read as the argument. The common preparation data (:ref:`setUpDb data section <testdata_notation-setupdb>`) is inserted once for each call to ``execute``, but if ``true`` is passed as the second argument, it is re-inserted for each test shot.

.. code-block:: java

  @Test
  void testRegisterUser() {
      support.execute("testRegisterUser");
  }

Make the data section name the same as the test method name. This makes the correspondence between test methods and test data easier to read. To read a data section with a different name, pass that name as the argument.

.. code-block:: java

  @Test
  void testRegister() {
      support.execute("testRegisterUser");   // Read the data section testRegisterUser
  }

Create test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Follow :ref:`How to Write Test Data <testdata_notation>` for the location and notation of test data. Write the test shots to execute according to :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`, and the preparation data common to the entire test class according to :ref:`Consolidate common preparation data <testdata_notation-setupdb>`. For examples, see :ref:`Test Data Examples <testdata_examples>`.

Write the test data for sending asynchronous message in the same format as for sending synchronous message (:ref:`Write messaging data <testdata_notation-messaging_data>`). This section describes where the notation differs for sending asynchronous message.

In sending asynchronous message, there is no response message, so there is no need to check that the response message matches the expected value. Therefore, the following are not required.

* ``responseMessage`` of the test shot list
* Data blocks of the response message (``RESPONSE_HEADER_MESSAGES`` and ``RESPONSE_BODY_MESSAGES``)

In normal-case tests, check that the message is sent as expected and that the status of the corresponding data in the temporary table is updated to "processed". The Action class for sending asynchronous message requires the request ID of the message as a startup parameter. Therefore, add a ``messageRequestId`` column to the test shot list and write the request ID of the message as its value. For the mechanism by which custom columns added to the test shot list are passed as command line options, see :ref:`Specify command line arguments <testdata_notation-command_line>`. Associate the expected value of the request message to be sent by writing its group ID in ``expectedMessage`` of the test shot list.

In abnormal-case tests, check the UPDATE statement that updates the status of the corresponding data to "send failure" when sending the message fails. Add an ``errorCase`` column to the test shot list and write ``true`` as its value. Since no message is sent in abnormal cases, there is no need to write the expected value of the request message. In ``expectedStatusCode``, write the exit code for abnormal termination.

.. important::

  To perform abnormal-case tests, switch the common Action class for sending asynchronous message to the Action class for testing. If ``errorCase`` is written without switching, the test runs as a normal case. Assume that the production component configuration file has the following dispatch handler settings.

  .. code-block:: xml

    <!-- Handler for dispatching -->
    <component name="requestPathJavaPackageMapping" class="nablarch.fw.handler.RequestPathJavaPackageMapping">
      <!-- Set the common action for sending asynchronous message -->
      <property name="basePackage" value="nablarch.fw.messaging.action.AsyncMessageSendAction" />
      <property name="immediate" value="false" />
    </component>

  In the component configuration file for testing, import the production component configuration file, and then override it by placing a definition with the same component name.

  .. code-block:: xml

    <!-- Settings that replace the handler for dispatching with the action for testing -->
    <component name="requestPathJavaPackageMapping" class="nablarch.fw.handler.RequestPathJavaPackageMapping">
      <property name="basePackage" value="nablarch.test.core.messaging.AsyncMessageSendActionForUt" />
      <property name="immediate" value="false" />
    </component>

Run the test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Run the test in the same way as a normal JUnit test. When the test runs, the test shot list of the data section is read, and the test shots are executed in order from the top. Each test shot is processed in the following order.

1. Preparation of input data (inserting preparation data into the database, creating input files, registering expected logs, and registering expected values of request messages)
2. Starting the main class
3. Checking the output results

The main class used is ``MainForRequestTesting``, the main class for testing. This class initializes the system repository from the component configuration file for testing, and restores the original repository after the test target is executed. This main class is used regardless of the handler configuration of the test target. If the handler configuration of the test target includes the Loop Control Handler in Request Thread, that handler must also be replaced with the handler for testing (see :ref:`Request Unit Test Settings (Nablarch Batch Application) <request_unit_test_setting_batch>`).

.. image:: images/batch/execute_sequence.png
  :scale: 100

Check the test results
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
For each test shot, the status code is checked. ``expectedStatusCode`` of the test shot list is compared with the exit code of the batch. ``expectedStatusCode`` is a required column. Define the column and always write the expected exit code. If the value is left empty, it does not match the exit code and the test fails.

In addition, the following checks are performed. Each of these checks is skipped if the corresponding column of the test shot list is blank.

* Database update contents. The expected values identified by the group ID written in ``expectedTable`` of the test shot list are compared with the state of the table.
* Output file contents. The expected values identified by the group ID written in ``expectedFile`` of the test shot list are compared with the contents of the output file.
* Request message contents. The expected values identified by the group ID written in ``expectedMessage`` of the test shot list are compared with the sent message. However, in a test where the application uses sending synchronous message, ``expectedMessage`` and ``responseMessage`` cannot be left blank. If a message is sent while they are blank, the test fails.
* Log output contents. The expected values identified by the group ID written in ``expectedLog`` of the test shot list are compared with the output log.

For how to write each column, see :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`. For how to write the data blocks of expected values, see :ref:`How to Write Test Data <testdata_notation>`.
