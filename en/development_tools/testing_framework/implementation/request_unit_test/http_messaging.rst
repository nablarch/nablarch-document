.. _request_unit_test_http_messaging:

Request Unit Test (HTTP Messaging)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

A request unit test of HTTP messaging is performed within the same framework as a request unit test of messaging with MOM. This page describes only the differences from messaging with MOM.

A request unit test of HTTP receive message is performed in the same way as receiving synchronous message in :ref:`Request Unit Test (Messaging with MOM) <request_unit_test_mom>`. A request unit test of HTTP send message is performed in the same way as sending synchronous message on the same page.

The test data and the component configuration are written differently from messaging with MOM. For how to write test data, see :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>` and :ref:`Write messaging data <testdata_notation-messaging_data>`. For the component configuration, see :ref:`Request Unit Test Settings (HTTP Messaging) <request_unit_test_setting_http_messaging>`.

How to use
--------------------------------------------------

Use the procedure in :ref:`Request Unit Test (Messaging with MOM) <request_unit_test_mom>` as is. There is no procedure specific to HTTP messaging.

Map the terms
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
For HTTP messaging, map the terms used in the description of sending synchronous message in :ref:`Request Unit Test (Messaging with MOM) <request_unit_test_mom>` as follows.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 50,50

  * - Term in messaging with MOM
    - Term in HTTP messaging
  * - Sending synchronous message
    - HTTP send message
  * - Send queue and receive queue
    - Communication destination
  * - ``RequestTestingMessagingProvider``
    - ``RequestTestingMessagingClient``
  * - ``expectedMessage`` and ``responseMessage`` of the test shot list
    - ``expectedMessageByClient`` and ``responseMessageByClient``

However, unlike ``RequestTestingMessagingProvider``, ``RequestTestingMessagingClient`` has no nested classes. The class itself asserts the request message and returns the response message.

In HTTP send message, the values of the framework control header of the request message are not compared. The data block of the header is used only to determine the number of messages sent and to check that its number of rows matches that of the body. The values of the body are compared.
