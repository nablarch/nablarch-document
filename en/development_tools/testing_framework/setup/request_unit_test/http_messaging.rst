.. _request_unit_test_setting_http_messaging:

Request Unit Test Settings (HTTP Messaging)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
Request unit tests of HTTP messaging are performed without preparing a communication destination. In tests that use HTTP send message, instead of actually sending messages, register a mockup class that verifies request messages and returns response messages based on the test data. In tests of HTTP receive message, settings are required only if the field names of the framework control header have been changed from the default. For how to implement tests, see :ref:`Request Unit Test (HTTP Messaging) <request_unit_test_http_messaging>`.

How to use
--------------------------------------------------

Register the mockup class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In request unit tests that use HTTP send message, use the mockup class :java:extdoc:`RequestTestingMessagingClient <nablarch.test.core.messaging.RequestTestingMessagingClient>` provided by the testing framework. The same applies when the test target uses HTTP send message in request unit tests of web applications or Nablarch batch applications. When this class is used, messages are not sent, and request messages are verified and response messages are returned based on the content of the test data. Register it in the component configuration file as follows.

.. code-block:: xml

  <!-- Client for HTTP communication -->
  <component name="defaultMessageSenderClient"
             class="nablarch.test.core.messaging.RequestTestingMessagingClient">
    <property name="charset" value="Shift-JIS"/>
  </component>

For the component name, use the name specified in ``messageSender.<request ID>.messageSenderClient`` of the environment configuration file. A component that is not referenced by this name is not used as the mockup class.

In ``charset``, specify the character encoding name of the messages output to the :ref:`messaging log <messaging_log>`. This item can be omitted. If omitted, ``UTF-8`` is used.

Request messages are verified after the test target is executed. At that point, the component settings have already been switched back from those specified in ``diConfig`` of the test shot list to the original settings. Therefore, register the base directory of the format definition files of request messages (``format`` of :ref:`file path management <file_path_management>`) in the component configuration file for testing (see :ref:`Setting Up the Testing Framework <testing_framework_introduction>`), not in the component configuration file of ``diConfig``. If it is not registered, the verification of request messages fails with ``Unknown basePathName: format``.

When test data in YAML format is used, in tests that reinitialize the system repository with ``diConfig``, also configure ``testDataParser`` in the file specified in ``diConfig`` (see :ref:`Change the test data format to YAML <testdata_setting-yaml>`).

.. _request_unit_test_setting_http_messaging-fw_header:

Specify the field names of the framework control header
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In tests of message receiving, if the :ref:`field names of the framework control header <testdata_notation-messaging_data>` have been changed from the default, set ``reader.fwHeaderfields`` in the environment configuration file and specify the field names separated by commas. This setting is common to HTTP messaging and :ref:`messaging with MOM <request_unit_test_setting_mom>`. The specified names are not added to the default field names; they replace all of the default field names. List all field names to be used, including fields whose names have not been changed. If the value contains spaces, the spaces are also treated as part of the field name, so do not put spaces before or after the commas.

.. code-block:: properties

  # List all field names of the framework control header to be used, separated by commas.
  reader.fwHeaderfields=requestId,addHeader

.. important::

  This setting is used for test data in both Excel format and YAML format. In YAML format, the keys that can be written in ``fw_header:`` are limited to the names specified in this setting (if omitted, ``requestId``, ``userId``, ``resendFlag``, and ``resultCode``), and writing any other key results in an error when the test data is read. This setting is not used in tests of message sending.
