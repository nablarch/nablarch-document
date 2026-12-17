.. _request_unit_test_setting_mom:

Request Unit Test Settings (Messaging with MOM)
=====================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
Request unit tests of messaging with MOM are performed without preparing an external MOM. In tests of message receiving, register a built-in messaging server that runs in the JVM only during test execution as the messaging provider, and replace the Loop Control Handler in Request Thread included in the production handler configuration with a handler for testing. In tests of sending synchronous message, instead of connecting to a queue, replace the provider with one that verifies request messages and returns response messages based on the test data. If the project has changed the field names of the framework control header, configure those names. For how to implement tests, see :ref:`Request Unit Test (Messaging with MOM) <request_unit_test_mom>`.

How to use
--------------------------------------------------

On this page, "the component configuration file for testing" refers to the component configuration file specified in the ``diConfig`` column of the test shot list, and the settings are written in that file. Since the system repository is reinitialized from this file when the test is executed, overwrites written in ``unit-test.xml`` directly under the classpath are not reflected.

Replace the Loop Control Handler in Request Thread
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In tests of receiving synchronous message and receiving asynchronous message, replace the :ref:`Loop Control Handler in Request Thread <request_thread_loop_handler>` with a handler for testing. This handler is included in the handler configuration of messaging with MOM, and the processing does not end if the production handler configuration is used unchanged. The replacement procedure is the same as for Nablarch batch applications. See :ref:`Replace the Loop Control Handler in Request Thread <request_unit_test_setting_batch-loop_handler>` in :ref:`Request Unit Test Settings (Nablarch Batch Application) <request_unit_test_setting_batch>`.

Register the messaging provider for message receiving
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In tests of receiving synchronous message and receiving asynchronous message, the testing framework sends the request message created from the test data to a queue, and in tests of receiving synchronous message, it receives the response message from the queue and verifies it. For this queue, a built-in messaging server that runs in the JVM only during test execution is used. There is no need to prepare an external MOM.

In the component configuration file for testing, register ``EmbeddedMessagingProvider``, which connects to the built-in messaging server. The component name is fixed to ``messagingProvider``. Since the testing framework gets the provider by this name from the configuration file specified in ``diConfig`` of the test shot list, registering it with a different name causes an exception when the test is executed.

The queue names are fixed to ``TEST.REQUEST`` for request messages and ``TEST.RESPONSE`` for response messages, and cannot be changed. Write these two names in ``queueNames``.

.. code-block:: xml

  <!-- Messaging provider that connects to the built-in messaging server -->
  <component name="messagingProvider"
             class="nablarch.test.core.messaging.EmbeddedMessagingProvider">
    <property name="queueNames">
      <list>
        <value>TEST.REQUEST</value>
        <value>TEST.RESPONSE</value>
      </list>
    </property>
  </component>

Replace the messaging provider with one for sending synchronous message
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In tests of sending synchronous message, queues are not accessed. ``RequestTestingMessagingProvider`` provided by the testing framework verifies request messages and creates and returns response messages. Register it in the component configuration file for testing as follows.

.. code-block:: xml

  <!-- Messaging provider for request unit tests -->
  <component name="messagingProvider"
             class="nablarch.test.core.messaging.RequestTestingMessagingProvider"/>

For the component name, use the name specified in ``messageSender.<request ID>.messagingProviderName`` of the environment configuration file. If there are no settings for each request ID, use the name specified in ``messageSender.DEFAULT.messagingProviderName``. By registering it with the same name as in the production component configuration file, it is replaced with the provider for testing. Place the overriding definition after the import of the production component configuration file.

When test data in YAML format is used, also configure ``testDataParser`` in this file (see :ref:`Change the test data format to YAML <testdata_setting-yaml>`).

.. important::

  Without this replacement, request messages are sent to the actual queue, and the check against the expected values of the request messages written in ``expectedMessage`` of the test shot list does not succeed.

Specify the field names of the framework control header
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The settings are the same as for HTTP messaging. See :ref:`Specify the field names of the framework control header <request_unit_test_setting_http_messaging-fw_header>` in :ref:`Request Unit Test Settings (HTTP Messaging) <request_unit_test_setting_http_messaging>`.
