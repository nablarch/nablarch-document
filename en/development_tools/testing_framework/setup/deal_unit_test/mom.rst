.. _deal_unit_test_setting_mom:

Subfunction Unit Test Settings (Messaging with MOM)
=====================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
Subfunction unit tests that use sending synchronous message are performed without preparing a queue. Register a mockup class that creates and returns response messages from the content described in the test data, with the same component name as the production messaging provider, to replace the processing that connects to the queue. For how to implement tests, see :ref:`Subfunction Unit Test (Messaging with MOM) <deal_unit_test_mom>`.

How to use
--------------------------------------------------

Register the mockup class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In subfunction unit tests that use sending synchronous message, use the mockup class :java:extdoc:`MockMessagingProvider <nablarch.test.core.messaging.MockMessagingProvider>` provided by the testing framework. When this class is used, queues are not accessed, and response messages are created from the content described in the test data and returned. Register it in the component configuration file as follows.

.. code-block:: xml

  <!-- Mock messaging provider -->
  <component name="messagingProvider"
             class="nablarch.test.core.messaging.MockMessagingProvider"/>

For the component name, use the name specified in ``messageSender.<request ID>.messagingProviderName`` of the environment configuration file. If there are no settings for each request ID, use the name specified in ``messageSender.DEFAULT.messagingProviderName``. By registering it with the same name as in the production component configuration file, it is replaced with the mockup class.

Since this setting is required only for subfunction unit tests, describe it in the component configuration file for testing. For how to switch configuration files for each environment, see :ref:`How to switch components in each environment (how to switch to mock) <how_to_change_componet_define>`.

.. important::

  When subfunction unit tests are executed on an application server, the mockup class and the classes that parse test data are required when the application runs. Therefore, do not add the following modules with the ``test`` scope.

  * ``nablarch-testing`` (mockup class)
  * ``nablarch-testing-yaml`` (when test data in YAML format is used)
  * ``nablarch-testing-default-configuration`` (when the default settings are loaded in the component configuration file. ``nullInterpreter``, ``compositeInterpreter``, and others referenced by the :ref:`configuration example for reading test data <deal_unit_test_setting_http_messaging-send_sync_test_data>` are defined in the default settings for both Excel format and YAML format)

  Since :ref:`Setting Up the Testing Framework <testing_framework_introduction>` and other pages add them with the ``test`` scope, in the build for subfunction unit tests (a build separated from the production build with a Maven profile or the like), replace the ``test`` scope declarations with declarations without a scope, as shown below.

  .. code-block:: xml

    <!-- Testing framework (build for subfunction unit tests) -->
    <dependency>
      <groupId>com.nablarch.framework</groupId>
      <artifactId>nablarch-testing</artifactId>
    </dependency>
    <!-- When test data in YAML format is used -->
    <dependency>
      <groupId>com.nablarch.framework</groupId>
      <artifactId>nablarch-testing-yaml</artifactId>
    </dependency>
    <!-- When the default settings are loaded in the component configuration file -->
    <dependency>
      <groupId>com.nablarch.configuration</groupId>
      <artifactId>nablarch-testing-default-configuration</artifactId>
    </dependency>

  If they are added without a scope, the ``compile`` scope applies, and these modules are also included in the war file. Do not deploy the war file created by the build for subfunction unit tests to the production environment.

The test data of response messages is not read unless both the base directory and the component that parses test data are configured. See :ref:`Configure reading of test data for sending synchronous message and HTTP send message <deal_unit_test_setting_mom-send_sync_test_data>`.

For the message format and how to describe the data, see :ref:`Write messaging data <testdata_notation-messaging_data>`.

.. _deal_unit_test_setting_mom-send_sync_test_data:

Configure reading of test data for sending synchronous message and HTTP send message
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The settings are the same as for HTTP messaging. See :ref:`Configure reading of test data for sending synchronous message and HTTP send message <deal_unit_test_setting_http_messaging-send_sync_test_data>` in :ref:`Subfunction Unit Test Settings (HTTP Messaging) <deal_unit_test_setting_http_messaging>`.
