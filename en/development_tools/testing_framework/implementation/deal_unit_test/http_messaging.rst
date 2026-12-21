.. _deal_unit_test_http_messaging:

Subfunction Unit Test (HTTP Messaging)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

The subfunction unit test of HTTP messaging targets web applications that use HTTP send message. By having the mockup class provided by the testing framework return response messages, it verifies that the subfunction as a whole is processed as expected without preparing the communication destination.

The subfunction unit test of a web application that uses HTTP send message uses the mockup class provided by the testing framework. For how to register it, see :ref:`Subfunction Unit Test Settings (HTTP Messaging) <deal_unit_test_setting_http_messaging>`.

The functions provided by the mockup class are the same as in :ref:`Subfunction Unit Test (Messaging with MOM) <deal_unit_test_mom>`. In HTTP messaging, read both "send queue" and "receive queue" in the description on that page as "communication destination".

How to use
--------------------------------------------------

The subfunction unit test proceeds in the same way as in :ref:`Subfunction Unit Test (Messaging with MOM) <deal_unit_test_mom>` when targeting a web application that uses sending synchronous message. However, the logs used to check the test results are not the same. The Map format and CSV format logs described on that page are not output. Regardless of the processing architecture, the request message and response message are output as the :ref:`messaging log <messaging_log>` at INFO level to the logger named ``MESSAGING``. This section describes how to write test data specific to HTTP messaging.

Create test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In the test data, define the format and data of the response messages returned by the mockup class. For how to write messages, see :ref:`Write messaging data <testdata_notation-messaging_data>`; for the configuration of the directory where test data is placed, see :ref:`Configure reading of test data for sending synchronous message and HTTP send message <deal_unit_test_setting_http_messaging-send_sync_test_data>`; for examples, see :ref:`Test Data Examples <testdata_examples>`.

For the response message, only the body data block (``RESPONSE_BODY_MESSAGES``) needs to be defined. To specify the response headers, also define the header data block (``RESPONSE_HEADER_MESSAGES``). The columns written there are passed unchanged to the application as the headers of the response message.

Do not define a data block for the request message. This is because the mockup class uses the format definition file, not the test data, when it outputs the sent request message to the log. This is different from messaging with MOM, where the format of the request message is defined.
