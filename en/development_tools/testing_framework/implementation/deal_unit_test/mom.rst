.. _deal_unit_test_mom:

Subfunction Unit Test (Messaging with MOM)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

The subfunction unit test of messaging with MOM is divided into two types depending on the test target. For applications that receive messages, when one subfunction is made up of multiple messages, the tests for each request are run in sequence within one test method. For web applications that use sending synchronous message, the subfunction as a whole is verified without preparing queues, by having the mockup class provided by the testing framework return response messages.

For receiving synchronous message, a subfunction is almost always completed by one message. If one request corresponds to one subfunction in this way, there is no need to perform the subfunction unit test. If one subfunction is made up of multiple messages, the subfunction unit test can be performed by running the tests for each request consecutively within one test method. The same applies to receiving asynchronous message.

The subfunction unit test of a web application that uses sending synchronous message uses the mockup class provided by the testing framework. The mockup class is registered under the same component name as the production messaging provider, and thereby replaces the processing that connects to queues. For how to register it, see :ref:`Subfunction Unit Test Settings (Messaging with MOM) <deal_unit_test_setting_mom>`.

The normal process flow of a web application that uses sending synchronous message, and the process flow when the subfunction unit test is performed using the mockup class, are shown below.

.. image:: images/mom/send_sync_mock_components.png
  :scale: 100

The mockup class provides the following three functions.

* **Returns response messages of your choice**

  * When a screen uses sending synchronous message, returns the response message needed for the subfunction unit test without connecting to the send queue and receive queue

* **Outputs request messages to the log**

  * Outputs the request messages sent from the screen to the log. By checking the output log, you can check whether the message was sent correctly. The output log can also be used as evidence

* **Causes failures**

  * Intentionally causes timeout errors and message send/receive errors that occur in sending synchronous message, so that tests of failure cases can be performed

Since the mockup class eliminates the need for queues, the subfunction unit test can be performed without installing middleware or configuring the environment.

.. important::

  The mockup class handles only sending synchronous message. Calling the ``receiveMessage`` method, which receives a response by specifying a message ID, throws ``UnsupportedOperationException``. The ``close`` method, which closes the connection, does nothing. The ``send`` and ``sendMessage`` methods, which send without waiting for a response, only output the request message to the log and return a fixed message ID.

How to use
--------------------------------------------------

How the subfunction unit test proceeds depends on the test target. When targeting an application that receives messages, it is the same as :ref:`Subfunction Unit Test (Nablarch Batch Application) <deal_unit_test_batch>`; when targeting a web application that uses sending synchronous message, it is the same as :ref:`Subfunction Unit Test (Web Application) <deal_unit_test_web>`. This section describes the points specific to messaging with MOM in the following order: how to create the test class, how to create test data, how to run the test, and how to check the test results.

Create a test class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When targeting an application that receives messages, create the test class so that it satisfies the following conditions.

* The package is the package of the subfunction under test.
* The class name is ``<subfunction ID>Test``.
* For receiving synchronous message, annotate the test class with :java:extdoc:`MessagingRequestTest <nablarch.test.junit5.extension.messaging.MessagingRequestTest>` and declare a field of type :java:extdoc:`MessagingRequestTestSupport <nablarch.test.core.messaging.MessagingRequestTestSupport>`. For receiving asynchronous message, annotate it with :java:extdoc:`MessagingReceiveTest <nablarch.test.junit5.extension.messaging.MessagingReceiveTest>` and declare a field of type :java:extdoc:`MessagingReceiveTestSupport <nablarch.test.core.messaging.MessagingReceiveTestSupport>`.

For receiving synchronous message with the subfunction ID ``M21AA03``, the test class is as follows.

.. code-block:: java

  package nablarch.sample.ss21AA03;

  import nablarch.test.core.messaging.MessagingRequestTestSupport;
  import nablarch.test.junit5.extension.messaging.MessagingRequestTest;

  @MessagingRequestTest
  class M21AA03Test {
      MessagingRequestTestSupport support;

      // Omitted
  }

Since the mockup class is registered in the component configuration file, it is not written in the test class.

Create test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When targeting an application that receives messages, the test data is written in the same way as :ref:`Subfunction Unit Test (Nablarch Batch Application) <deal_unit_test_batch>`. For how to write the expected values of request messages and response messages, see :ref:`Write messaging data <testdata_notation-messaging_data>`.

When using the mockup class, define the format and data of the response message. For the request message, define only the format. Prepare test data for each request ID. The data section with the fixed name ``message`` is read from the data container named after the request ID. For example, if the request ID is ``RM21AA0101``, in Excel format, write it in the ``message`` sheet of ``RM21AA0101.xlsx``. For how to write messages, see :ref:`Write messaging data <testdata_notation-messaging_data>`; for the configuration of the directory where test data is placed, see :ref:`Configure reading of test data for sending synchronous message and HTTP send message <deal_unit_test_setting_http_messaging-send_sync_test_data>`.

The mockup class operates on the assumption that the framework control header of the request message has a field named ``requestId``. For the meaning of the request ID handled here, see :ref:`Request Unit Test (Messaging with MOM) <request_unit_test_mom-request_id>`.

Run the test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
If sending synchronous message is used multiple times for the same request ID within one subfunction, write that many response messages in the test data. The mockup class returns the response messages one by one in the order written. The count of how many have been returned is not reset while the application server is running. For an example with two response messages, see :ref:`Place response messages for sending synchronous message <testdata_examples-send_sync_response>`. The first synchronous send returns the first message, and the second synchronous send returns the second message.

When the timestamp of the test data is updated, the mockup class reloads the test data and resets the next response message to be returned to the first one. When you edit the test data manually and redo the test, you can continue testing without restarting the application server. This also works when you repeat the test with the same data: save the test data again to update its timestamp.

Check the test results
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The mockup class outputs the sent request message to the log in both Map format and CSV format. In addition, the request message and response message are also output as the :ref:`messaging log <messaging_log>` at INFO level to the logger named ``MESSAGING``. The Map format log is used for debugging, and the CSV format log is used when obtaining it as evidence. Each of the following output examples shows only the message part extracted from the log. Whether the date and time or the logger name is added depends on the log output settings.

An output example in Map format is shown below. The indentation at the beginning of lines is a tab.

.. code-block:: text

  request id=[RM11AD0101]. following message has been sent:
    message fw header = {requestId=RM11AD0101, testCount=, resendFlag=0, reserved=}
    message body      = {authors=test3, title=test1, publisher=test2}

An output example in CSV format is shown below.

.. code-block:: text

  request id=[RM11AD0102]. following message has been sent:
  message header =
  "requestId","testCount","resendFlag","reserved"
  "RM11AD0102","","0",""
  message body   =
  "authors","title","publisher"
  "test3","test1","test2"

In both formats, the order of the items is not necessarily the order written in the format definition.

The Map format log is output to the logger named ``MESSAGING_MAP``, and the CSV format log to the logger named ``MESSAGING_CSV``, at DEBUG level. Switch the output destination in the log settings. A configuration example of ``log.properties`` is shown below. Add to the existing values of ``writerNames`` and ``availableLoggersNamesOrder``. Since the order of ``availableLoggersNamesOrder`` is significant, write them before the logger settings that match ``.*`` (see :ref:`log`). In this example, the Map format log is output to the standard output and the application log file, and the CSV format log is output to a dedicated log file.

.. code-block:: properties

  # Add the writer and loggers for the message log to the existing keys
  writerNames=stdout,appFile,MESSAGING_CSV
  availableLoggersNamesOrder=MESSAGING_CSV,MESSAGING_MAP,root

  # Writer for the CSV format message log (outputs to ./messaging-evidence.log)
  writer.MESSAGING_CSV.className=nablarch.core.log.basic.FileLogWriter
  writer.MESSAGING_CSV.filePath=./messaging-evidence.log
  writer.MESSAGING_CSV.formatter.className=nablarch.core.log.basic.BasicLogFormatter
  writer.MESSAGING_CSV.formatter.format=$message$

  # Logger for the CSV format message log
  loggers.MESSAGING_CSV.nameRegex=MESSAGING_CSV
  loggers.MESSAGING_CSV.level=DEBUG
  loggers.MESSAGING_CSV.writerNames=MESSAGING_CSV

  # Logger for the Map format message log
  loggers.MESSAGING_MAP.nameRegex=MESSAGING_MAP
  loggers.MESSAGING_MAP.level=DEBUG
  loggers.MESSAGING_MAP.writerNames=stdout,appFile
