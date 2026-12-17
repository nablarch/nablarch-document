.. _deal_unit_test_setting_http_messaging:

Subfunction Unit Test Settings (HTTP Messaging)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
Subfunction unit tests that use HTTP send message are performed without preparing a communication destination. Instead of actually sending messages, register a mockup class that creates and returns response messages from the content described in the test data. For how to implement tests, see :ref:`Subfunction Unit Test (HTTP Messaging) <deal_unit_test_http_messaging>`.

How to use
--------------------------------------------------

Register the mockup class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In subfunction unit tests that use HTTP send message, use the mockup class :java:extdoc:`MockMessagingClient <nablarch.test.core.messaging.MockMessagingClient>` provided by the testing framework. When this class is used, messages are not sent, and response messages are created from the content described in the test data and returned. Register it in the component configuration file as follows.

.. code-block:: xml

  <!-- Client for HTTP communication -->
  <component name="defaultRealTimeMessagingClient"
             class="nablarch.test.core.messaging.MockMessagingClient">
    <property name="charset" value="Shift-JIS"/>
  </component>

The component name is specified in the same way as in :ref:`Request Unit Test Settings (HTTP Messaging) <request_unit_test_setting_http_messaging>`.

In ``charset``, specify the character encoding name of the messages output to the :ref:`messaging log <messaging_log>`. This item can be omitted. If omitted, ``UTF-8`` is used.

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

The test data of response messages is not read unless both the base directory and the component that parses test data are configured. Configure them in :ref:`Configure reading of test data for sending synchronous message and HTTP send message <deal_unit_test_setting_http_messaging-send_sync_test_data>`.

For the message format and how to describe the data, see :ref:`Write messaging data <testdata_notation-messaging_data>`.

.. _deal_unit_test_setting_http_messaging-send_sync_test_data:

Configure reading of test data for sending synchronous message and HTTP send message
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In subfunction unit tests that use sending synchronous message or HTTP send message, the mockup class reads response messages from the test data. This setting is common to HTTP messaging and :ref:`messaging with MOM <deal_unit_test_setting_mom>`. Reading requires the settings of the base directory of the test data and of the component that parses test data. Since neither is included in the default settings of the testing framework, describe them in the component configuration file for testing. If they are not configured, an exception occurs when the test is executed. For how to switch configuration files for each environment, see :ref:`How to switch components in each environment (how to switch to mock) <how_to_change_componet_define>`.

Set the base directory of the test data to the key ``sendSyncTestData`` of :ref:`file path management <file_path_management>`. Also set the base directory of the format definition files of messages (``format``) in the same component. Register the component that parses test data with the name ``messagingTestDataParser``. For the file naming rules under the base directory, see :ref:`Write messaging data <testdata_notation-messaging_data>`.

The specification of the base directory and the settings of the component that parses test data and of the classes that interpret test data notation differ depending on the format of the test data. The settings for Excel format and YAML format are each described below.

The correspondence between the placement of test data under the base directory and the data sections is shown below.

.. image:: ../images/http_messaging/send_sync_testdata_layout.png
  :scale: 100

.. tip::

  It is recommended to specify the base directory with a file system path (``file:``) rather than the classpath (``classpath:``). If a file system path is specified, the test data can be edited while the application server is running, and testing can continue as it is.

For Excel format
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
.. code-block:: xml

  <!-- Base directories of the test data and the format definition files -->
  <component name="filePathSetting"
             class="nablarch.core.util.FilePathSetting" autowireType="None">
    <property name="basePathSettings">
      <map>
        <entry key="sendSyncTestData" value="file:/path/to/test/message"/>
        <entry key="format" value="classpath:web/format"/>
      </map>
    </property>
    <property name="fileExtensions">
      <map>
        <entry key="sendSyncTestData" value="xlsx"/>
        <entry key="format" value="fmt"/>
      </map>
    </property>
  </component>

  <!-- Component that parses test data -->
  <component name="messagingTestDataParser"
             class="nablarch.test.core.reader.BasicTestDataParser">
    <property name="testDataReader">
      <component class="nablarch.test.core.reader.PoiXlsReader"/>
    </property>
    <property name="interpreters">
      <list>
        <component-ref name="nullInterpreter"/>
        <component-ref name="quotationTrimmer"/>
        <component-ref name="compositeInterpreter"/>
      </list>
    </property>
  </component>

The default settings ``nablarch/test/test-data.xml`` imported by the :ref:`component configuration file for testing <testing_framework_introduction-test_component_config>` import ``nablarch/test/test-data-interpreter.xml``. Of the classes that interpret :ref:`special notation <testdata_notation-special_notation>` (Interpreters) defined in this file, specify the following three.

* ``nullInterpreter``

  * Converts a cell containing ``null`` to Java null

* ``quotationTrimmer``

  * Removes the leading and trailing double quotes from a cell enclosed in double quotes

* ``compositeInterpreter``

  * Converts ``${character type,number of characters}`` to a string of that character type

In ``sendSyncTestData`` of ``fileExtensions``, specify the extension (``xlsx`` or ``xls``) of the test data files actually placed. Files that do not match the specified extension are not read. Place one file for each request ID under the base directory.

For YAML format
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
.. code-block:: xml

  <!-- Base directories of the test data and the format definition files -->
  <component name="filePathSetting"
             class="nablarch.core.util.FilePathSetting" autowireType="None">
    <property name="basePathSettings">
      <map>
        <entry key="sendSyncTestData" value="file:/path/to/test/message"/>
        <entry key="format" value="classpath:web/format"/>
      </map>
    </property>
    <property name="fileExtensions">
      <map>
        <entry key="format" value="fmt"/>
      </map>
    </property>
  </component>

  <!-- Component that parses test data -->
  <component name="messagingTestDataParser"
             class="nablarch.test.core.reader.YamlTestDataParser">
    <property name="interpreters">
      <list>
        <component-ref name="compositeInterpreter"/>
      </list>
    </property>
  </component>

Only ``compositeInterpreter``, which converts ``${character type,number of characters}`` to a string of that character type, needs to be specified in ``interpreters``. Since null, empty strings, and double quotes are handled by the YAML syntax, do not specify ``nullInterpreter`` or ``quotationTrimmer``, which are specified for Excel format. Do not specify ``testDataReader``. :java:extdoc:`YamlTestDataParser <nablarch.test.core.reader.YamlTestDataParser>` reads YAML files directly and does not use this setting.

.. important::

  Do not set ``sendSyncTestData`` in ``fileExtensions``. In YAML format, the directory with the same name as the request ID is referenced, so if an extension is set, the test data is not found and an exception occurs when the test is executed.
