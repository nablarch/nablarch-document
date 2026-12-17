.. _request_unit_test_rest:

Request Unit Test (RESTful Web Service)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

A request unit test of a RESTful web service is performed by sending a request to the built-in server started by the testing framework and verifying the returned response.

Like the :ref:`Request Unit Test (Web Application) <request_unit_test_web>`, a request unit test of a RESTful web service is performed using the built-in server. It requires more modules than the other processing architectures. Add the modules and complete the component configuration in advance, according to :ref:`Request Unit Test Settings (RESTful Web Service) <request_unit_test_setting_rest>`.

Create the test class by injecting ``RestTestSupport`` or ``SimpleRestTestSupport``. ``SimpleRestTestSupport`` holds the built-in server, and ``RestTestSupport`` inherits from it and additionally holds the database-related functions (``DbAccessTestSupport``). A request sent by a test method is received by Nablarch Application Framework, which runs as a web application on the built-in server and calls the Action to be tested. The results of the Action referencing and updating tables are compared with the expected values written in the test data.

.. image:: images/rest/request_test_components.png
  :scale: 100

The main classes and resources covered on this page are shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,45,25

  * - Name
    - Role
    - Creation unit
  * - Request unit test class
    - Implements the test logic.
    - Create one per class to be tested (Action).
  * - Test data
    - Describes the preparation data to be stored in tables, expected values, HTTP parameters, and so on.
    - Create one per test class, as needed.
  * - Class to be tested (Action)
    - The class to be tested. Includes each class that implements the business logic from the Action onward.
    - Create one class per subfunction.
  * - ``RestTestSupport`` and ``SimpleRestTestSupport``
    - Provide functions such as starting the built-in server and asserting status codes, which are required for request unit tests. Injected into the test class. ``RestTestSupport`` is a class that adds database-related functions to ``SimpleRestTestSupport``.
    - \-

How to use
--------------------------------------------------

A request unit test is implemented with the following flow. Create a test class into which the support class provided by the testing framework is injected, and in a test method annotated with ``@Test``, generate a request, send it, and check the result. If preparation data for the database is required, also create test data.

Create a test class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Inject one of the following support classes provided by the testing framework into the test class. Both classes have the same functions for generating and sending requests and checking results.

* ``nablarch.test.core.http.RestTestSupport``: A class that inherits from ``SimpleRestTestSupport`` and adds database-related functions. The composed annotation is :java:extdoc:`RestTest <nablarch.test.junit5.extension.http.RestTest>`.
* ``nablarch.test.core.http.SimpleRestTestSupport``: A class without database-related functions. Use this class if database-related functions are not required. The composed annotation is :java:extdoc:`SimpleRestTest <nablarch.test.junit5.extension.http.SimpleRestTest>`.

.. tip::

  When using ``RestTestSupport``, the ``testDataParser`` component must be prepared (``dbInfo`` is set as its property). For how to configure it, see :ref:`Request Unit Test Settings (RESTful Web Service) <request_unit_test_setting_rest>`. If no dependency on the database is required, the component definitions can be simplified by using ``SimpleRestTestSupport``.

The overall structure of the test class is shown below. The details of each step are described in the following sections.

.. code-block:: java

  import nablarch.fw.web.HttpResponse;
  import nablarch.fw.web.RestMockHttpRequest;
  import nablarch.test.core.http.RestTestSupport;
  import nablarch.test.junit5.extension.http.RestTest;
  import org.json.JSONException;
  import org.junit.jupiter.api.Test;
  import org.skyscreamer.jsonassert.JSONAssert;
  import org.skyscreamer.jsonassert.JSONCompareMode;

  import static com.jayway.jsonpath.matchers.JsonPathMatchers.hasJsonPath;
  import static org.hamcrest.MatcherAssert.assertThat;
  import static org.hamcrest.Matchers.hasSize;

  @RestTest  //Set the composed annotation on the test class
  class SampleTest {
      RestTestSupport support;  //RestTestSupport is injected

      @Test  //Add the annotation
      void testsThatTheProjectListCanBeObtained() throws JSONException {
          String message = "Get the project list";

          RestMockHttpRequest request = support.get("/projects");               //Generate the request
          HttpResponse response = support.sendRequest(request);                 //Send the request
          support.assertStatusCode(message, HttpResponse.Status.OK, response);  //Check the result

          assertThat(response.getBodyString(), hasJsonPath("$", hasSize(10)));    //Verify the response body using json-path-assert

          JSONAssert.assertEquals(message, support.readTextResource(getClass(), "testsThatTheProjectListCanBeObtained.json")
                  , response.getBodyString(), JSONCompareMode.LENIENT);                  //Verify the response body using JSONAssert
      }
  }

The database-related functions are implemented by delegating processing from ``RestTestSupport`` to ``DbAccessTestSupport``. For details of ``DbAccessTestSupport``, see :ref:`Component Unit Test <component_unit_test>`. However, the following methods of ``DbAccessTestSupport`` are not required in request unit tests of RESTful web services, and are intentionally not delegated to avoid misleading application programmers.

* ``public void beginTransactions()``
* ``public void commitTransactions()``
* ``public void rollbackTransactions()``
* ``public void endTransactions()``
* ``public void setThreadContextValues(String sheetName, String id)``
* ``public void assertSqlResultSetEquals(String message, String sheetName, String id, SqlResultSet actual)``
* ``public void assertSqlRowEquals(String message, String sheetName, String id, SqlRow actual)``
* ``public void assertTableEquals(String message, String sheetName, boolean failIfNoDataFound)``
* ``public TestSupport getTestSupport()``

The other overloads of ``assertTableEquals`` are delegated.

.. tip::

  The database-related functions are delegated for the convenience of application programmers. However, for testing RESTful web services, rather than tests that check table contents with the delegated ``assertTableEquals`` and similar methods, tests that query the APIs published as services and check the data held by the system without depending on the database are recommended.

Create a test method
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Annotate the test method with ``@Test``, and build the request to send to the test target in it. An ``HttpRequest`` instance is required to send a request to the built-in server. The support class provides the following five methods so that instances of ``RestMockHttpRequest``, which extends ``HttpRequest`` for request unit tests, can be created easily.

.. code-block:: java

  RestMockHttpRequest get(String uri)
  RestMockHttpRequest post(String uri)
  RestMockHttpRequest put(String uri)
  RestMockHttpRequest patch(String uri)
  RestMockHttpRequest delete(String uri)

Pass the request URI to be tested as the argument. These methods generate a ``RestMockHttpRequest`` instance based on the received request URI, set the HTTP method corresponding to the method name, and return it. To set data other than the URI, such as request parameters, set it on the returned instance.

Set the request body with the ``setBody`` method. Any object can be passed as the argument. If ``setBody`` is called when the Content-Type header is not set, ``application/json`` is set. If the Content-Type is ``application/json``, the passed object, including a string, is converted to JSON. If a string is passed, it becomes a quoted and escaped JSON string, and the string itself does not become the body as is. To use an already built JSON string as the body as is, set a Content-Type other than ``application/json`` (such as ``text/plain``).

To create a ``RestMockHttpRequest`` instance with an HTTP method other than these, use the following method. Pass the HTTP method as the first argument and the request URI to be tested as the second argument.

.. code-block:: java

  RestMockHttpRequest newRequest(String httpMethod, String uri)

.. tip::

  ``RestMockHttpRequest`` overrides methods to return its own instance, so that parameters and other values can be set with a fluent interface. For details of the available methods, see the :java:extdoc:`Javadoc <nablarch.fw.web.RestMockHttpRequest>`.

  An example of building a request is shown below.

  .. code-block:: java

    RestMockHttpRequest request = support.post("/projects")
                                             .setHeader("Authorization","Bearer token")
                                             .setCookie(cookie);

Create test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Follow :ref:`How to Write Test Data <testdata_notation>` for the location and notation of test data. However, in request unit tests of RESTful web services, only the following two data sections are read automatically.

* Preparation data common to the entire test class (see :ref:`Consolidate common preparation data <testdata_notation-setupdb>`)
* Preparation data for each test method (make the data section name the same as the test method name; see :ref:`Correspondence between test classes and test data <testdata_notation-file_structure>`)

Test data other than these two can also be written, but in that case, the processing to get the values must be implemented in the test class according to :ref:`Write LIST_MAP data <testdata_notation-list_map>`. To reduce the amount of this implementation, ``RestTestSupport`` provides the following methods.

.. code-block:: java

  List<Map<String, String>> getListMap(String sheetName, String id)
  List<Map<String, String[]>> getListParamMap(String sheetName, String id)
  Map<String, String[]> getParamMap(String sheetName, String id)

.. tip::

  In processing architectures other than RESTful web services, one set of test data is required per test class. In request unit tests of RESTful web services, however, no error occurs even if test data does not exist, and only the data insertion into the database is skipped.

Run the test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The support class starts the built-in server before the test method is executed. Calling the following method of the support class sends a request to the started built-in server.

.. code-block:: java

  HttpResponse sendRequest(HttpRequest request)

Check the test results
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Two things are checked: the HTTP status code of the response and the response body. Use the method provided by the testing framework to check the status code, and use an external library to verify the response body.

Check the status code
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Call the following method of the support class to check that the HTTP status code of the response is as expected.

.. code-block:: java

  void assertStatusCode(String message, HttpResponse.Status expected, HttpResponse response)

Pass the following values as arguments.

* Message on assertion failure
* Expected status code (an enum value of ``HttpResponse.Status``)
* The ``HttpResponse`` instance returned from the built-in server

If the expected status code does not match the status code of the response, the assertion fails.

Verify the response body
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The testing framework does not provide a mechanism for verifying the response body. Use libraries such as `JSONAssert (external site) <https://jsonassert.skyscreamer.org/>`_, `json-path-assert (external site) <https://github.com/json-path/JsonPath/tree/master/json-path-assert>`_, and `XMLUnit (external site) <https://github.com/xmlunit/user-guide/wiki>`_ according to the requirements of each project.

.. tip::

  If a :doc:`RESTful web service project <../../../../application_framework/application_framework/blank_project/setup_blankProject/setup_WebService>` is created from the archetype, these three libraries are listed in ``pom.xml``. Remove or replace libraries as needed.

When verifying the response body, you may want to prepare the expected body as a JSON file or an XML file. Since some external libraries, such as JSONAssert, accept only ``String`` as the argument for the expected value, the support class provides the following method that reads a file and converts it to ``String``.

.. code-block:: java

  String readTextResource(Class<?> testClass, String fileName)

Specify the ``Class`` object of the test class itself (``getClass()``) as the first argument. This method reads the file with the name specified in the second argument from the resources in the directory with the same name as the specified class, and converts it to ``String``. The files are placed as follows.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,45,25

  * - File type
    - Directory
    - File name
  * - Test class source file
    - ``<PROJECT_ROOT>/src/test/java/com/example/``
    - ``SampleTest.java``
  * - Expected value file of the response body
    - ``<PROJECT_ROOT>/src/test/resources/com/example/SampleTest/``
    - ``response.json`` (the name specified in the ``fileName`` argument)
