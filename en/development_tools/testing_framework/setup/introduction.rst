.. _testing_framework_introduction:

Setting Up the Testing Framework
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
To use the testing framework, perform the following three steps regardless of the type of test: add the dependencies, prepare the component configuration file for testing, and register the transaction used to insert test data. Complete all of them before writing tests. Settings specific to a type of test or a processing architecture are configured on the subsequent pages.

How to use
--------------------------------------------------

Add the testing framework to the dependencies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The testing framework is provided as ``nablarch-testing``. The default settings loaded by the component configuration file for testing (such as ``nablarch/test/test-data.xml`` and ``nablarch/test/test-transaction.xml``) are provided by a separate module, ``nablarch-testing-default-configuration``. Since both are used only in tests, add them to the dependencies with the ``test`` scope. However, a subfunction unit test executed on an application server requires mockup classes and other classes at runtime. Therefore, add them without a scope only in a build for testing that is separate from the production build (such as a Maven profile). Do not deploy the war file created by this build to the production environment. For details, see :ref:`Subfunction Unit Test Settings (HTTP Messaging) <deal_unit_test_setting_http_messaging>` and :ref:`Subfunction Unit Test Settings (Messaging with MOM) <deal_unit_test_setting_mom>`.

.. code-block:: xml

  <!-- Testing framework -->
  <dependency>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing</artifactId>
    <scope>test</scope>
  </dependency>
  <!-- Default settings of the testing framework -->
  <dependency>
    <groupId>com.nablarch.configuration</groupId>
    <artifactId>nablarch-testing-default-configuration</artifactId>
    <scope>test</scope>
  </dependency>

.. tip::

  Some processing architectures use a dedicated module. If the dedicated module depends on ``nablarch-testing``, there is no need to add ``nablarch-testing`` separately. The required modules are listed on the relevant page, such as :ref:`Request Unit Test Settings (RESTful Web Service) <request_unit_test_setting_rest>`.

.. _testing_framework_introduction-test_component_config:

Prepare the component configuration file for testing
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The testing framework loads ``unit-test.xml`` directly under the classpath as the component configuration file when tests are executed. In this file, import the production component configuration file and then add the settings required for testing. For a component whose configuration differs from production, define a component with the same name after the import to overwrite it (:ref:`repository-override_bean`). On the subsequent pages, "the component configuration file for testing" refers to this file, and all settings for it are written here. However, request unit tests of Nablarch batch applications and of messaging are executed after the system repository is reinitialized from the component configuration file specified in the ``diConfig`` column of the test shot list. On those settings pages, "the component configuration file for testing" refers instead to the file specified in ``diConfig``, and the settings are written in that file. In these tests, if test data in YAML format is used and the test target uses sending synchronous message or HTTP send message, also configure ``testDataParser`` in the file specified in ``diConfig`` (see :ref:`Change the test data format to YAML <testdata_setting-yaml>`).

The environment configuration files loaded by the imported production component configuration file are used as is. Write setting values used only in tests and setting values that differ from production in an environment configuration file for testing, and load it from the component configuration file for testing with the config-file element (:ref:`repository-user_environment_configuration`). Since a value loaded later takes precedence, place the config-file element after the import. On the subsequent pages, setting values to be written "in the environment configuration file" are written in this environment configuration file for testing.

.. code-block:: xml

  <component-configuration
          xmlns="http://tis.co.jp/nablarch/component-configuration"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://tis.co.jp/nablarch/component-configuration https://nablarch.github.io/schema/component-configuration.xsd">

    <!-- Production component configuration file -->
    <import file="web-component-configuration.xml"/>

    <!-- Default settings of the testing framework (add the required ones according to each page) -->
    <import file="nablarch/test/test-data.xml"/>
    <import file="nablarch/test/test-transaction.xml"/>

    <!-- Overwrite production settings -->
    <component name="..." class="..."/>

    <!-- Environment configuration file for testing -->
    <config-file file="unit-test.properties"/>

  </component-configuration>

.. _testing_framework_introduction-test_transaction:

Register the transaction used to insert test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The testing framework inserts preparation data into the database and retrieves table contents in a transaction separate from the process under test. A component named ``testTran`` is used for this transaction. The name is fixed and cannot be changed. If it is not registered, an exception occurs when the preparation data is inserted.

The default settings ``nablarch/test/test-transaction.xml`` define :java:extdoc:`SimpleDbTransactionManager <nablarch.core.db.transaction.SimpleDbTransactionManager>` with this name. Import this file in the component configuration file for testing.

.. code-block:: xml

  <import file="nablarch/test/test-transaction.xml"/>

This definition refers to components named ``connectionFactory`` and ``transactionFactory``. If the production component configuration file registers the connection factory or the transaction factory under a different name, do not import the file. Define the same content yourself instead.

.. code-block:: xml

  <!-- Transaction used to insert and retrieve test data -->
  <component name="testTran" class="nablarch.core.db.transaction.SimpleDbTransactionManager">
    <property name="dbTransactionName" value="test"/>
    <property name="connectionFactory" ref="connectionFactory"/>
    <property name="transactionFactory" ref="jdbcTransactionFactory"/>
  </component>
