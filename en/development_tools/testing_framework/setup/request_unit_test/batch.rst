.. _request_unit_test_setting_batch:

Request Unit Test Settings (Nablarch Batch Application)
============================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
Request unit tests of Nablarch batch applications may not end if they run with the production handler configuration unchanged. This is because the Loop Control Handler in Request Thread keeps searching for request data, so in configurations that include this handler, replace it with a handler for testing. In tests of sending asynchronous message, replace the messaging provider with one that, instead of sending request messages to a queue, holds them and checks them against the expected values. For how to implement tests, see :ref:`Request Unit Test (Nablarch Batch Application) <request_unit_test_batch>`.

Batches that read and write fixed-length files also require the default values of the directives written in the test data and the registration of field data types for testing. For how to configure them, see :ref:`Configure the default values of directives <testdata_setting-directive_defaults>` and :ref:`Register field data types for testing <testdata_setting-test_data_types>`.

How to use
--------------------------------------------------

On this page, "the component configuration file for testing" refers to the component configuration file specified in the ``diConfig`` column of the test shot list, and the settings are written in that file. Since the system repository is reinitialized from this file when the test is executed, overwrites written in ``unit-test.xml`` directly under the classpath are not reflected.

If test data in YAML format is used and the test target uses sending synchronous message or HTTP send message, also configure ``testDataParser`` in the file specified in ``diConfig`` (see :ref:`Change the test data format to YAML <testdata_setting-yaml>`).

.. _request_unit_test_setting_batch-loop_handler:

Replace the Loop Control Handler in Request Thread
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Applications whose handler configuration includes the :ref:`Loop Control Handler in Request Thread <request_thread_loop_handler>` cannot perform request unit tests with the production handler configuration unchanged. This handler repeatedly executes the subsequent handlers until there is a request to stop the process. Since the search for request data continues even after the prepared request data has been processed, the processing does not end. This handler is included in the handler configurations of :ref:`Messaging Using Tables as Queues <db_messaging>` and :ref:`Messaging with MOM <mom_messaging>`.

:java:extdoc:`OneShotLoopHandler <nablarch.test.OneShotLoopHandler>` provided by the testing framework ends the repetition when there is no more data for the subsequent handlers to process. When the handler is replaced with this one, control returns to the test code when the processing of the prepared request data is completed. Assume that the production component configuration file has the following settings of the Loop Control Handler in Request Thread.

.. code-block:: xml

  <!-- Loop Control Handler in Request Thread -->
  <component name="requestThreadLoopHandler" class="nablarch.fw.handler.RequestThreadLoopHandler">
    <!-- Setting of property values is omitted -->
  </component>

In the component configuration file for testing, overwrite these settings with the same component name. Place the overriding definition after the import of the production component configuration file. Redefining the handler queue (``<list name="handlerQueue">``) with the same name does not overwrite it, so replace the handler by its component name.

.. code-block:: xml

  <!-- Replace the Loop Control Handler in Request Thread with the handler for testing -->
  <component name="requestThreadLoopHandler" class="nablarch.test.OneShotLoopHandler"/>

Replace the messaging provider with one for sending asynchronous message
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In request unit tests of sending asynchronous message, messages are not sent to a queue. The request messages to be sent are held by ``RequestTestingMessagingProvider`` provided by the testing framework and checked against the expected values written in the test data. Register it in the component configuration file for testing as follows.

.. code-block:: xml

  <!-- Messaging provider for request unit tests -->
  <component name="messagingProvider"
             class="nablarch.test.core.messaging.RequestTestingMessagingProvider"/>

For the component name, use the name given to the messaging provider in the production component configuration file. By registering it with the same name, it is replaced with the provider for testing. Place the overriding definition after the import of the production component configuration file.

.. important::

  Without this replacement, request messages are sent to the actual queue, and the testing framework cannot hold the request messages. The check against the expected values of the request messages written in ``expectedMessage`` of the test shot list fails due to a mismatch in the number of messages sent.
