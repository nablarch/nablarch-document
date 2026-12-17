.. _request_unit_test_setting_rest:

Request Unit Test Settings (RESTful Web Service)
===================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
Request unit tests of RESTful web services cannot be executed unless a dedicated module and the built-in server settings are added. This page covers these additions and the settings to be overwritten according to the execution environment, such as the directory deployed to the built-in server and the handler queue. For how to implement tests, see :ref:`Request Unit Test (RESTful Web Service) <request_unit_test_rest>`.

How to use
--------------------------------------------------

Add the required modules and component settings
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Request unit tests of RESTful web services require the following three modules. Since all of them are used only in tests, add them to the dependencies with the ``test`` scope.

.. code-block:: xml

  <!-- Testing framework for RESTful web services -->
  <dependency>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing-rest</artifactId>
    <scope>test</scope>
  </dependency>
  <!-- Default settings of the testing framework -->
  <dependency>
    <groupId>com.nablarch.configuration</groupId>
    <artifactId>nablarch-testing-default-configuration</artifactId>
    <scope>test</scope>
  </dependency>
  <!-- Implementation of the built-in server -->
  <dependency>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing-jetty12</artifactId>
    <scope>test</scope>
  </dependency>

.. tip::

  ``nablarch-testing-rest`` depends on ``nablarch-testing``. By adding the above three modules, the APIs provided by the :ref:`testing framework <testing_framework_about>` can also be used.

The settings of the testing framework are described in the component configuration file for testing. To execute request unit tests of RESTful web services, describe the loading of the configuration file provided as the default settings and the registration of the factory that creates the built-in server.

.. code-block:: xml

  <import file="nablarch/test/rest-request-test.xml"/>
  <component name="httpServerFactory" class="nablarch.fw.web.httpserver.HttpServerFactoryJetty12"/>

.. important::

  ``nablarch-testing-jetty12`` provides only the classes of the built-in server and the :ref:`Request Unit Data Creation Tool <request_data_tool>`. Since it does not register components, if ``httpServerFactory`` is not registered, an exception occurs when the built-in server is created.

.. tip::

  If a :doc:`RESTful web service project <../../../../application_framework/application_framework/blank_project/setup_blankProject/setup_WebService>` is created from the archetype, the above dependencies and settings are already described.

When a test class that uses :java:extdoc:`RestTestSupport <nablarch.test.core.http.RestTestSupport>` handles the database, also register the ``testDataParser`` component, which parses test data. For an example, see :ref:`Change the default values of omitted table columns <testdata_setting-column_default_values>`.

Change setting values in the component configuration file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When the default settings are loaded, :java:extdoc:`RestTestConfiguration <nablarch.test.core.http.RestTestConfiguration>` is registered with the component name ``restTestConfiguration``. To change setting values that depend on the execution environment, overwrite this component with the same name. Place the overwriting description after the loading of the default settings. The main setting items are as follows. The default value column shows the values that take effect when the default settings are loaded.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,50,25

  * - Setting item name
    - Description
    - Default value
  * - ``webBaseDir``
    - Root directory of the web application deployed to the built-in server
    - ``src/main/webapp``
  * - ``webFrontControllerKey``
    - Component name of the :ref:`Web Front Controller <web_front_controller>` from which the handler queue executed on the built-in server is obtained
    - ``webFrontController``

If the root directory is divided into multiple directories, specify them in ``webBaseDir`` separated by commas. This applies to configurations that have a separate web module common to the project. The built-in server searches the directories in the specified order and uses the first resource found.

.. code-block:: xml

  <component name="restTestConfiguration" class="nablarch.test.core.http.RestTestConfiguration">
    <property name="webBaseDir" value="/path/to/web-a/,/path/to/web-common"/>
  </component>

Specify ``webFrontControllerKey`` when the :ref:`Web Front Controller <web_front_controller>` is registered with a component name other than ``webFrontController``. This applies to configurations that use both a web application and a RESTful web service and define multiple Web Front Controllers with different handler configurations. For an example of the component definition, see :ref:`Change the name of the delegating web front controller <change_web_front_controller_name>`. If this item is not specified, the handler queue for the web application is executed on the built-in server.

.. code-block:: xml

  <component name="restTestConfiguration" class="nablarch.test.core.http.RestTestConfiguration">
    <property name="webFrontControllerKey" value="jaxrsController"/>
  </component>
