.. _request_unit_test_setting_web:

Request Unit Test Settings (Web Application)
====================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
Request unit tests of web applications become ready to run when the implementation module of the built-in server and the default settings ``nablarch/test/http-request-test.xml`` are added and the factory that creates the built-in server is registered. This page describes these additions and how to overwrite items to be changed according to the execution environment and the conventions of the project, such as the output destination of HTML dumps and whether HTML checks are performed. It also shows how to shorten test execution time by suppressing the copying of HTML resources performed for HTML dumps. For how to implement tests, see :ref:`Request Unit Test (Web Application) <request_unit_test_web>`.

How to use
--------------------------------------------------

Add the required modules and component settings
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Request unit tests of web applications run the application under test on the built-in server. In addition to ``nablarch-testing``, which is added in :ref:`Setting Up the Testing Framework <testing_framework_introduction>`, add the implementation of the built-in server to the dependencies with the ``test`` scope.

.. code-block:: xml

  <!-- Implementation of the built-in server -->
  <dependency>
    <groupId>com.nablarch.framework</groupId>
    <artifactId>nablarch-testing-jetty12</artifactId>
    <scope>test</scope>
  </dependency>

In the component configuration file for testing, describe the loading of the configuration file provided as the default settings and the registration of the factory that creates the built-in server.

.. code-block:: xml

  <import file="nablarch/test/http-request-test.xml"/>
  <component name="httpServerFactory" class="nablarch.fw.web.httpserver.HttpServerFactoryJetty12"/>

.. important::

  The default settings do not register ``httpServerFactory``. ``nablarch-testing-jetty12`` also only provides the class and does not register the component, so if ``httpServerFactory`` is not registered, an exception occurs when the built-in server is created.

.. tip::

  If a :doc:`web project <../../../../application_framework/application_framework/blank_project/setup_blankProject/setup_Web>` is created from the archetype, the above dependencies and settings are already described.

Register the setting items in the component configuration file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When the default settings (``nablarch/test/http-request-test.xml``) are loaded, :java:extdoc:`HttpTestConfiguration <nablarch.test.core.http.HttpTestConfiguration>` is registered with the component name ``httpTestConfiguration``. To change setting values that depend on the execution environment, overwrite this component with the same name. Place the overwriting description after the loading of the default settings. The main setting items are as follows. The default value column shows the values that take effect when the default settings are loaded.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 22,48,30

  * - Setting item name
    - Description
    - Default value
  * - ``htmlDumpDir``
    - Directory to which HTML dumps are output (hereinafter referred to as the dump directory)
    - ``./tmp/html_dump``
  * - ``webBaseDir``
    - Root directory of the web application
    - ``src/main/webapp``
  * - ``xmlComponentFile``
    - Component configuration file used when request unit tests are executed
    - Not applicable
  * - ``userIdSessionKey``
    - Session scope key that stores the ID of the logged-in user
    - ``user.id``
  * - ``exceptionRequestVarKey``
    - Request scope key in which :java:extdoc:`ApplicationException <nablarch.core.message.ApplicationException>` is stored
    - ``nablarch_application_error``
  * - ``dumpFileExtension``
    - Extension of HTML dumps
    - ``html``
  * - ``httpHeader``
    - Values sent as HTTP request headers
    - ``Content-Type`` is ``application/x-www-form-urlencoded``, and ``Accept-Language`` is ``ja JP``
  * - ``sessionInfo``
    - Values stored in the session scope
    - ``commonHeaderLoginUserName`` is ``リクエスト単体テストユーザ`` (request unit test user), and ``commonHeaderLoginDate`` is ``20100914``
  * - ``htmlResourcesExtensionList``
    - Extensions of the HTML resources copied to the dump directory
    - ``css``, ``jpg``, ``js``, ``less``, ``png``, ``template``, ``woff``, ``eot``, ``svg``, and ``ttf``
  * - ``htmlResourcesRoot``
    - Directory used to determine whether to suppress the copying of HTML resources. Specify it as a path relative to ``htmlDumpDir`` (see :ref:`Suppress the copying of HTML resources <request_unit_test_setting_web-skip_resource_copy>`)
    - ``../htmlResources``
  * - ``jsTestResourceDir``
    - Directory in which resources used in automated JavaScript tests are placed
    - ``src/test/webapp``
  * - ``backup``
    - Whether to back up the dump directory
    - ``true``
  * - ``htmlResourcesCharset``
    - Character encoding of the HTML resources whose paths are rewritten. ``css``, ``js``, and ``template`` are rewritten regardless of the ``htmlResourcesExtensionList`` setting
    - ``UTF-8``
  * - ``checkHtml``
    - Whether to perform HTML checks
    - ``true``
  * - ``htmlChecker``
    - Object that performs HTML checks. Specify an instance of a class that implements :java:extdoc:`HtmlChecker <nablarch.test.tool.htmlcheck.HtmlChecker>`. For details, see :ref:`HTML Check Tool <html_check_tool>`
    - :java:extdoc:`Html4HtmlChecker <nablarch.test.tool.htmlcheck.Html4HtmlChecker>` set according to the ``htmlCheckerConfig`` setting
  * - ``htmlCheckerConfig``
    - Path of the configuration file of the HTML Check Tool. When this item is set, :java:extdoc:`Html4HtmlChecker <nablarch.test.tool.htmlcheck.Html4HtmlChecker>` with the specified configuration file applied is set to ``htmlChecker``
    - ``src/test/resources/nablarch/test/http-request-test/html-check-config.csv``
  * - ``ignoreHtmlResourceDirectory``
    - List of directory names to be excluded from copying among the HTML resources
    - ``.svn``
  * - ``tempDirectory``
    - Directory to which JSPs are compiled
    - ``target/tmp``
  * - ``uploadTmpDirectory``
    - Directory that temporarily stores uploaded files. Files to be uploaded that are prepared in the test are copied to this directory before they are processed. This prevents the files to be uploaded themselves from being moved
    - ``./tmp``
  * - ``dumpVariableItem``
    - Whether to remove variable items from HTML dumps. Variable items refer to JSESSIONID and the token for preventing double submission. Since both have different values for each test execution, specify ``true`` to make HTML dumps have the same content every time. Note that the meaning is the opposite of what the property name suggests
    - ``false``

.. important::

  When ``checkHtml`` is left as ``true``, either ``htmlChecker`` or ``htmlCheckerConfig`` must be set. If neither is set, an exception occurs when an HTML check is performed on an HTML response with a status code less than 500. Since the default settings set ``htmlCheckerConfig``, this does not occur when the default settings are loaded. Be careful when assembling the component configuration file without loading the default settings.

Multiple directories can be specified in ``webBaseDir`` separated by commas. Use this when the root directory is divided into multiple directories, such as when there is a web module common to the project. Resources are searched in the specified order.

.. code-block:: xml

  <property name="webBaseDir" value="/path/to/web-a/,/path/to/web-common"/>

When ``xmlComponentFile`` is set, the system repository is reinitialized with the specified component configuration file immediately before a request is sent. Normally, it does not need to be set. Set it only when the settings need to differ between class unit tests and request unit tests.

.. tip::

  Specifying version control directories (``.svn`` or ``.git``) in ``ignoreHtmlResourceDirectory`` improves the performance of copying HTML resources.

.. tip::

  If the default settings are not loaded and ``tempDirectory`` is not specified either, ``./work`` becomes the compilation directory due to the default behavior of the built-in server (Jetty). If ``./work`` does not exist, the temporary directory of the OS becomes the output destination.

An example is shown below. The following values are set in ``sessionInfo``. Some items explicitly describe the same values as the default values.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,25,45

  * - Key
    - Value
    - Description
  * - ``commonHeaderLoginUserName``
    - ``リクエスト単体テストユーザ``
    - Login user name displayed in the common header area
  * - ``commonHeaderLoginDate``
    - ``20100914``
    - Login date and time displayed in the common header area

.. code-block:: xml

  <component name="httpTestConfiguration" class="nablarch.test.core.http.HttpTestConfiguration">
    <property name="htmlDumpDir" value="./tmp/html_dump"/>
    <property name="webBaseDir" value="src/main/webapp"/>
    <property name="userIdSessionKey" value="user.id"/>
    <property name="httpHeader">
      <map>
        <entry key="Content-Type" value="application/x-www-form-urlencoded"/>
        <entry key="Accept-Language" value="ja JP"/>
      </map>
    </property>
    <property name="sessionInfo">
      <map>
        <entry key="commonHeaderLoginUserName" value="リクエスト単体テストユーザ"/>
        <entry key="commonHeaderLoginDate" value="20100914"/>
      </map>
    </property>
    <property name="htmlResourcesExtensionList">
      <list>
        <value>css</value>
        <value>js</value>
        <value>jpg</value>
      </list>
    </property>
    <property name="backup" value="true"/>
    <property name="htmlResourcesCharset" value="UTF-8"/>
    <property name="ignoreHtmlResourceDirectory">
      <list>
        <value>.svn</value>
      </list>
    </property>
    <property name="tempDirectory" value="webTemp"/>
    <property name="htmlCheckerConfig"
      value="src/test/resources/nablarch/test/http-request-test/html-check-config.csv"/>
  </component>

.. _request_unit_test_setting_web-skip_resource_copy:

Suppress the copying of HTML resources
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When the following system property is specified at test execution, HTML resources are not copied when the HTML dumps of :ref:`Request Unit Test (Web Application) <request_unit_test_web>` are output. If static HTML resources such as CSS and image files are not edited frequently, there is no need to copy the HTML resources every time a test is executed, so this system property may be set.

.. code-block:: bash

  -Dnablarch.test.skip-resource-copy=true

.. important::

  When this system property is specified, HTML resources are no longer copied, so edits to HTML resources such as CSS are not reflected in HTML dumps.

.. tip::

  HTML resources are copied to the dump directory of each test class. Whether to suppress copying is determined by whether the directory specified in ``htmlResourcesRoot`` relative to ``htmlDumpDir`` exists (with the default settings, ``htmlResources`` at the same level as ``htmlDumpDir``). This directory is not created by the testing framework, and if it does not exist, HTML resources are copied regardless of whether this system property is specified.
