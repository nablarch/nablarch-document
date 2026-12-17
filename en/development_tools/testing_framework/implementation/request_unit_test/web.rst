.. _request_unit_test_web:

Request Unit Test (Web Application)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

A request unit test of a web application is performed by sending a request to the built-in server started by the testing framework and verifying the returned HTML and the state of the database.

In a request unit test of a web application, the test shots written in the test data (:ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`) are executed one by one, and the testing framework handles everything from generating the request to checking the results. The test code only needs to specify the URI to be tested and any checks that the testing framework does not provide. Complete the component configuration required to run the test in advance, according to :ref:`Request Unit Test Settings (Web Application) <request_unit_test_setting_web>`.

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
    - Describes the preparation data to be stored in tables, expected values, HTTP request parameters, and so on.
    - Create one per test class.
  * - Class to be tested (Action)
    - The class to be tested. Includes each class that implements the business logic from the Action onward.
    - Create one class per subfunction.
  * - ``BasicHttpRequestTestTemplate``
    - Provides the standard processing that executes test shots one by one. Injected into the test class.
    - \-
  * - ``TestCaseInfo``
    - Holds the information of a test shot defined in the test data.
    - \-

These classes and the built-in server all run on the same JVM. Therefore, server-side objects such as requests and sessions can be manipulated from the test code.

.. image:: images/web/request_test_components.png
  :scale: 100

The test approach of outputting an HTML dump using the built-in server targets thin-client web applications in which one request causes one screen transition. For applications that use Ajax or rich clients, the layout cannot be checked with the HTML dump.

.. tip::

  This document uses JSP as the View technology, but the HTML dump can also be output with View technologies other than JSP, as long as the entire screen is rendered on the servlet container.

Tests of file upload and email sending are also types of request unit tests of a web application. In both cases, their own preparation and checks are added to the procedure described below (:ref:`Prepare upload files <request_unit_test_web-upload_file>` and :ref:`Check email send requests <request_unit_test_web-mail>`).

How to use
--------------------------------------------------

A request unit test is implemented by creating a test class into which the support class provided by the testing framework is injected, and calling ``execute`` of the support class in a test method annotated with ``@Test``.

Create a test class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Create the test class by setting the composed annotation and specifying the base URI to be tested. This section describes three topics: injecting the support class, specifying the base URI, and processing that handlers perform and therefore does not need to be written in the test class.

Inject the support class
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Create the test class so that it meets the following conditions.

* The package is the same as the Action class to be tested.
* The class name is ``<Action class name>RequestTest``.
* Set :java:extdoc:`BasicHttpRequestTest <nablarch.test.junit5.extension.http.BasicHttpRequestTest>` on the test class and declare a field of type :java:extdoc:`BasicHttpRequestTestTemplate <nablarch.test.core.http.BasicHttpRequestTestTemplate>`. If the project has its own extended template implementation, use a field of that type and the corresponding composed annotation (:ref:`Expansion example <standard_usage-extension>`).

If the Action class to be tested is ``nablarch.sample.management.user.UserSearchAction``, the test class is as follows.

.. code-block:: java

  package nablarch.sample.management.user;

  // Omitted

  @BasicHttpRequestTest(baseUri = "/action/management/user/UserSearchAction/")
  class UserSearchActionRequestTest {

      BasicHttpRequestTestTemplate support;

      // Omitted

  }

The support class executes the test shots written in the test data one by one with the following procedure. The preparation data common to the entire test class (``setUpDb``) is inserted once for each call to ``execute``, before entering this loop.

* Get the test shot list (``testShots``) from the test data.
* Repeat the following for each obtained test shot.

  * Insert the preparation data of the test shot into the database.
  * Generate ``ExecutionContext`` and ``HttpRequest``.
  * If ``isValidToken`` of the test shot is ``true``, set a token.
  * Call the extension point invoked before the request is sent (``beforeExecute``).
  * Send the request to the test target.
  * Verify the execution result.
  * Call the extension point invoked after the request is sent (``afterExecute``).

.. image:: images/web/execute_sequence.png
  :scale: 100

.. tip::

  ``HttpRequestTestSupport`` provides the function to start the built-in server and the assertions required for request unit tests. The functions required for tests that use the database are implemented by this class delegating processing to :java:extdoc:`DbAccessTestSupport <nablarch.test.core.db.DbAccessTestSupport>`. Therefore, preparation data insertion and table verification can be performed in the same way as in the :ref:`Component Unit Test <component_unit_test>`.

Specify the base URI
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Specify the base URI in the ``baseUri`` attribute of the composed annotation :java:extdoc:`BasicHttpRequestTest <nablarch.test.junit5.extension.http.BasicHttpRequestTest>`, as in the example in the previous section. The URI to which the request is sent is built by concatenating the value specified here and the request ID specified in the test shot. For how to specify the request ID, see :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`.

For how the specified value is handled, see :ref:`Use BasicHttpRequestTestTemplate <standard_usage-base_uri>`.

Omit processing performed by handlers from the test class
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Unlike a class unit test, a request unit test calls the test target via handlers. Therefore, the following processing that was written in the test class in a class unit test does not need to be written.

* Setting values in ``ThreadContext``. This is not required because the handlers set them. Specify the ID of the logged-in user in the ``context`` column of the test shot. The specified value is stored in ``user.id`` of the session (``userIdSessionKey`` on the settings page). If the application holds authentication information in another way, set that information in the session in ``beforeExecute`` of ``Advice``, described later.
* Transaction control. Since the handlers commit, there is no need to commit explicitly from the test class.

The following methods of ``DbAccessTestSupport`` are not required in request unit tests because the handlers perform them, as described above. To avoid misleading application programmers, these methods are intentionally not delegated and cannot be called from the test class.

* ``public void beginTransactions()``
* ``public void commitTransactions()``
* ``public void rollbackTransactions()``
* ``public void endTransactions()``
* ``public void setThreadContextValues(String sheetName, String id)``

Create a test method
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Create test methods so that they correspond one-to-one with data sections (see :ref:`Correspondence between test classes and test data <testdata_notation-file_structure>`). This section describes five topics: how to split test methods, calling the method that runs the test, inserting specific processing before and after execution, setting the token of the double submission prevention function, and building the request and execution context.

Split test methods
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Determine the test methods to create with the following procedure.

* For each request ID (for each Action method), classify the test shots into normal cases and abnormal cases, and create a test method for each. If there are no abnormal cases, such as a simple screen transition from a menu, create only the test method for normal cases.
* Consider whether the verification items for screen display can be included in either the normal-case or abnormal-case test method. If mixing normal cases, abnormal cases, and screen display verification in one data section makes the test data cumbersome to write, create a separate test method for screen display verification. Otherwise, include them in the normal-case or abnormal-case test method.

An example of splitting into normal cases, abnormal cases, and screen display verification is shown below. By default, the data section name is the same as the test method name (described later).

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 20,25,55

  * - Request ID
    - Action method name
    - Test method name (= data section name)
  * - ``USERS00101``
    - ``doUsers00101``
    - ``testUsers00101Normal`` (normal cases), ``testUsers00101Abnormal`` (abnormal cases), and ``testUsers00101View`` (screen display verification)

.. tip::

  Test methods are split to prevent a single data section from becoming cumbersome and less readable. Even in cases other than this example, if packing various test shots into one data section reduces readability, split the data section.

Call the method that runs the test
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Annotate the test method with ``@Test``, and call ``execute`` of the support class in it. If no specific processing is required before and after execution, use ``execute`` without arguments.

.. code-block:: java

  @Test
  void testUsers00101Normal() {
      support.execute();
  }

``execute`` without arguments reads the data section with the same name as the test method. To use a data section name different from the test method name, call the overloaded method that takes the data section name as an argument.

.. code-block:: java

  void execute()
  void execute(String sheetName)
  void execute(boolean shouldSetUpDb)
  void execute(String sheetName, boolean shouldSetUpDb)

.. tip::

  If ``false`` is specified for ``shouldSetUpDb``, insertion of the preparation data common to the entire test class (``setUpDb``) can be skipped.

Insert specific processing before and after execution
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The support class standardizes the processing required for every test shot. Depending on the test shot, specific processing is required in addition to this, for example, when you want to check the contents of an entity stored in the request scope.

If specific preparation or result check processing is required, call one of the following overloaded methods that take :java:extdoc:`Advice <nablarch.test.core.http.Advice>` as an argument, and insert the processing before and after the request is sent.

.. code-block:: java

  void execute(Advice<INF> advice)
  void execute(String sheetName, Advice<INF> advice)
  void execute(Advice<INF> advice, boolean shouldSetUpDb)
  void execute(String sheetName, Advice<INF> advice, boolean shouldSetUpDb)

:java:extdoc:`BasicAdvice <nablarch.test.core.http.BasicAdvice>` provides the following two methods, which are called before and after the request is sent, respectively.

.. code-block:: java

  void beforeExecute(TestCaseInfo testCaseInfo, ExecutionContext context)
  void afterExecute(TestCaseInfo testCaseInfo, ExecutionContext context)

An implementation example is shown below.

.. code-block:: java

  @Test
  void testMenus00102Normal() {
      support.execute(new BasicAdvice() {
          // Called before the request is sent
          @Override
          public void beforeExecute(TestCaseInfo testCaseInfo,
                  ExecutionContext context) {
              // Write the preparation processing here
          }

          // Called after the request is sent
          @Override
          public void afterExecute(TestCaseInfo testCaseInfo,
                  ExecutionContext context) {
              // Write the result check processing here
          }
      });
  }

.. tip::

  It is not necessary to override both methods. Override only the ones you need. Also, it is not necessary to write all the processing in these methods. If the code becomes long, or if there is processing common to multiple test methods, extract it into private methods.

``TestCaseInfo`` provides the information of the test shot being executed. The main methods used in result check processing are as follows.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,60

  * - Method
    - Value obtained
  * - ``getTestCaseName()``
    - A name that identifies the test shot (``<data section name>_Shot<number>_<description>``). Used in the message on assertion failure and in the file name of the HTML dump
  * - ``getSheetName()``
    - Data section name
  * - ``getTestCaseNo()``
    - Test shot number
  * - ``getHttpRequest()``
    - The ``HttpRequest`` used to send the request

.. _how_to_set_token_in_request_unit_test:

Set the token of the double submission prevention function
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Since the double submission prevention function (:ref:`Preventing double submission <tag-double_submission>`) works on both the server side and the client side, the server-side behavior is checked in the request unit test, and the client-side behavior is checked in the subfunction unit test.

In a test of a URI with double submission prevention applied, a valid token must be issued and set in the session before the request is sent. If ``true`` is specified in the ``isValidToken`` column of the test shot, the support class issues and sets a token. If ``false`` is specified, no token is set, so you can confirm that the double submission prevention function works by checking that an error occurs. For details of the column, see :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`.

To set a token from the test code without using the request generated by the support class, call the following method. A token is issued and stored in the request parameters and the session.

.. code-block:: java

  void setValidToken(HttpRequest request, ExecutionContext context)

To control whether to set a token with the test data, use the following method. If the third argument is ``true``, it behaves the same as ``setValidToken``. If it is ``false``, the token in the session is invalidated. The token in the request parameters is not removed. This eliminates the need to write branching logic in the test class.

.. code-block:: java

  void setToken(HttpRequest request, ExecutionContext context, boolean valid)

An implementation example is shown below.

.. code-block:: java

  // Assume that the value obtained from the test data ("true" or "false") is
  // stored in isValidToken. If "true", a token is set
  support.setToken(request, context, Boolean.parseBoolean(isValidToken));

Build the request and execution context
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Instances of ``HttpRequest`` and ``ExecutionContext`` are required to send a request to the built-in server. When ``execute`` is used, they are generated automatically from the contents of the test shot, so there is no need to build them in the test code. To build a test without using test shots, generate the instances with the following methods.

.. code-block:: java

  HttpRequest createHttpRequest(String requestUri, Map<String, String[]> params)
  HttpRequest createHttpRequest(String requestUri, String httpMethod, Map<String, String[]> params)
  ExecutionContext createExecutionContext(String userId)

``createHttpRequest`` generates and returns an ``HttpRequest`` instance based on the received request URI and request parameters. The overloaded method that does not specify the HTTP method sets ``POST``. To set data other than the request parameters and URI, set it on the returned instance.

Specify the user ID as the argument of ``createExecutionContext``. The specified user ID is stored in ``user.id`` of the session (``userIdSessionKey`` on the settings page).

Pass the generated instances to the following method to send the request. The built-in server is started and the request is sent. Specify the ``Class`` object of the test class itself (``getClass()``) as the first argument. The name of the specified class is used to determine the output directory of the HTML dump. The name specified as the second argument becomes the file name of the HTML dump.

.. code-block:: java

  HttpResponse execute(Class<?> testClass, String caseName, HttpRequest req, ExecutionContext ctx)

Create test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Follow :ref:`How to Write Test Data <testdata_notation>` for the location and notation of test data. For examples, see :ref:`Test Data Examples <testdata_examples>`. This section describes the data blocks that the support class reads automatically and the preparation of upload files required for file upload tests.

Write the data blocks read by the support class
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The support class automatically reads the following data blocks.

* Preparation data common to the entire test class (see :ref:`Consolidate common preparation data <testdata_notation-setupdb>`)
* Test shot list (see :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`)
* HTTP request parameters (``requestParams``) and expected values of the response (``responseResult``) (see :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`)
* Preparation data and expected values referenced from the columns of test shots

Other test data can also be written. In that case, write it according to :ref:`Write LIST_MAP data <testdata_notation-list_map>`, and implement the processing to get the values in the test code. Use ``getListMap`` to get them (described later).

.. tip::

  The request parameters to be written in the test shot list can be obtained from the output HTML dump using the :ref:`Request Unit Data Creation Tool <request_data_tool>`. This eliminates the need to copy parameter names by hand. The tool produces test data in Excel format.

.. _request_unit_test_web-upload_file:

Prepare upload files
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
In a file upload test, specify the upload file by writing ``${attach:file path}`` as the value of an HTTP request parameter. For details of the notation, see :ref:`Write special values such as null, empty strings, and line breaks <testdata_notation-special_notation>`.

There are two ways to prepare the file to be uploaded.

* **Place the file in advance.** Use this method for binary files such as image files. Specify the path to the placed file in ``${attach:...}``.
* **Write the file contents in the test data.** This method can be used for fixed-length files and CSV files. When the test runs, the testing framework creates the file based on this data. For how to write the data block of a file, see :ref:`Write file data <testdata_notation-file_data>`.

.. tip::

  Even when uploading fixed-length files or CSV files, the file can be placed in advance in the same way as a binary file. However, for maintainability of the test data, it is better to write the file contents in the test data.

Run the test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Run the test in the same way as a normal JUnit test. The support class starts the built-in server and sends the request.

An HTML dump is output for each test shot. For the output directory (hereinafter referred to as the dump directory) and the settings for the contents of the HTML dump, see :ref:`Request Unit Test Settings (Web Application) <request_unit_test_setting_web>`.

Check the test results
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The support class automatically checks the following items for each test shot. Since what to check is specified in the columns of the test shot list, there is no need to write check processing in the test code. For details of the columns, see :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`.

* Check of the HTTP status code (``expectedStatusCode``)
* Check of the message ID stored in the application exception (``expectedMessageId``)
* Check of the values in the request scope (``responseResult``)
* Check of the search results (``expectedSearch``)
* Check of the table update results (``expectedTable``)
* Check of the forward destination URI (``forwardUri``)
* Check of the content length, content type, and file name of the downloaded file (``expectedContentLength``, ``expectedContentType``, and ``expectedContentFileName``)
* Check of the request message sent synchronously (``expectedMessage``; ``expectedMessageByClient`` for HTTP send message)

This section describes four checks performed in ``afterExecute`` for items that cannot be checked with the above (checking values in the request scope, checking object properties, checking application messages, and checking downloaded files), and two checks performed without writing test code (checking email send requests and visually checking the HTML dump).

Check request scope values
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
If the columns of the test shot list alone are not enough, such as when multiple types of search results are stored in the request scope, get the values in ``afterExecute`` and check them. The following example checks that two types of search results each match the expected values.

.. code-block:: java

  @Test
  void testMenus00103() {
      support.execute(new BasicAdvice() {
          @Override
          public void afterExecute(TestCaseInfo testCaseInfo,
                  ExecutionContext context) {

              String message = testCaseInfo.getTestCaseName();
              String sheetName = testCaseInfo.getSheetName();
              String no = testCaseInfo.getTestCaseNo();

              // Check the group search results
              SqlResultSet actualGroup = (SqlResultSet) context.getRequestScopedVar("allGroup");
              support.assertSqlResultSetEquals(message, sheetName, "expectedUgroup" + no, actualGroup);

              // Check the use case search results
              SqlResultSet actualUseCase = (SqlResultSet) context.getRequestScopedVar("allUseCase");
              support.assertSqlResultSetEquals(message, sheetName, "expectedUseCase" + no, actualUseCase);
          }
      });
  }

Use the following methods according to the type of the stored value.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,75

  * - Value type
    - Method to use
  * - ``SqlResultSet``
    - ``assertSqlResultSetEquals(String message, String sheetName, String id, SqlResultSet actual)``
  * - ``SqlRow``
    - ``assertSqlRowEquals(String message, String sheetName, String id, SqlRow actual)``
  * - Entity or Form
    - ``assertEntity(String sheetName, String id, Object actual)``
  * - Other than the above
    - Write the processing to read the expected values, and then check with the API of the testing framework or JUnit

An example of checking an entity or Form is shown below. Write the expected values in the same format as the setter and getter tests of the :ref:`Entity Unit Test <entity_unit_test>`. In this case, however, the setter field is not required.

.. code-block:: java

  @Test
  void testUsers00302Normal() {
      support.execute(new BasicAdvice() {
          @Override
          public void afterExecute(TestCaseInfo testCaseInfo,
                  ExecutionContext context) {
              String sheetName = testCaseInfo.getSheetName();

              // ID of the expected value (prefix "systemAccount" + test shot number)
              String expectedSystemAccountId = "systemAccount" + testCaseInfo.getTestCaseNo();
              // Get the actual value from the request scope
              Object actualSystemAccount = context.getRequestScopedVar("systemAccount");
              support.assertEntity(sheetName, expectedSystemAccountId, actualSystemAccount);
          }
      });
  }

.. tip::

  When a Form is stored in the request scope, it can be checked in the same way as an entity, unless the property holds another Form. If the property holds another Form, get that Form and then check it in the same way as an entity.

To check a value of a type other than the above, write the processing to get the expected value from the test data. Use ``getListMap`` to get it.

.. code-block:: java

  @Test
  void testUsers00303Normal() {
      support.execute(new BasicAdvice() {
          @Override
          public void afterExecute(TestCaseInfo testCaseInfo, ExecutionContext context) {
              // Get the expected value from the test data (the data section has the same name as the test method)
              List<Map<String, String>> expected =
                      support.getListMap(testCaseInfo.getSheetName(), "result_1");
              // Get the actual value from the request scope after the test is executed
              List<Map<String, String>> actual = context.getRequestScopedVar("pageData");
              // Static method of nablarch.test.Assertion
              Assertion.assertListMapEquals(expected, actual);
          }
      });
  }

Check object properties
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
To check the properties of an object obtained from the request scope or elsewhere, use the following methods. To check a single entity or Form, the ``assertEntity`` described above can also be used, but use these methods to check an array or a list, or to specify the message on assertion failure. Specify the message on assertion failure as the first argument, the data section name as the second argument, the ID of the expected value as the third argument, and the object to be checked as the fourth argument.

.. code-block:: java

  void assertObjectPropertyEquals(String message, String sheetName, String id, Object actual)
  void assertObjectArrayPropertyEquals(String message, String sheetName, String id, Object[] actual)
  void assertObjectListPropertyEquals(String message, String sheetName, String id, List<?> actual)

Write the expected values in ``LIST_MAP``. Write the property name as the key and the property value used for the check as the value. For how to write them, see :ref:`Write LIST_MAP data <testdata_notation-list_map>`.

An implementation example is shown below.

.. code-block:: java

  @Test
  void testRW11AC0301Normal() {
      support.execute(new BasicAdvice() {
          @Override
          public void afterExecute(TestCaseInfo testCaseInfo,
                  ExecutionContext context) {
              String message = testCaseInfo.getTestCaseName();
              String sheetName = testCaseInfo.getSheetName();

              UserForm form = (UserForm) context.getRequestScopedVar("user_form");
              UsersEntity users = form.getUsers();

              // Check the properties kanjiName, kanaName, and mailAddress of users
              support.assertObjectPropertyEquals(message, sheetName, "expectedUsers", users);
          }
      });
  }

Check application messages
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The messages stored in the application exception are checked by the support class if they are specified in the ``expectedMessageId`` column of the test shot list. To check them directly in ``afterExecute``, call the following method.

.. code-block:: java

  void assertApplicationMessageId(String expectedCommaSeparated, ExecutionContext actual)

Pass the expected message IDs (comma-separated if there are multiple) and the ``ExecutionContext`` used to send the request as arguments. The assertion fails if no exception occurs even though expected message IDs are specified, or if an exception other than an application exception occurs.

.. tip::

  Since message IDs are compared after sorting, there is no need to worry about their order when writing them in the test data.

Check downloaded files
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Downloaded files are output to the same directory as the HTML dump. The file name is ``<data section name>_Shot<number>_<description>_<downloaded file name>``.

Write the expected file contents in the test data, and check them with ``assertFile`` of :java:extdoc:`FileSupport <nablarch.test.core.file.FileSupport>`. For how to write the data block of a file, see :ref:`Write file data <testdata_notation-file_data>`.

.. code-block:: java

  FileSupport fileSupport = new FileSupport(getClass());

  @Test
  void testRW11AC0104Download() {
      support.execute(new BasicAdvice() {
          @Override
          public void afterExecute(TestCaseInfo testCaseInfo, ExecutionContext context) {
              String msgOnFail = "Assertion of the downloaded CSV file of the user list search results failed.";
              fileSupport.assertFile(msgOnFail, "testRW11AC0104Download");
          }
      });
  }

.. _request_unit_test_web-mail:

Check email send requests
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
In :ref:`Sending Emails <mail>`, the business application only calls the API for email send requests, and the email itself is sent by the email send batch. Therefore, the scope checked in the request unit test is up to the point where the email send request is accepted and stored in the database.

.. image:: images/web/mail_request_components.png
  :scale: 100

Check that the request is correctly stored in the three tables: the email send request table, the email send recipient table, and the email attachment file table. As with other tests, write the expected values of these three tables in the test data.

Visually check the HTML dump
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Open the output HTML dump in a browser and check it visually.

.. image:: images/web/html_dump_layout.png
  :scale: 100

A directory is created for each test class under the dump directory, and the HTML dump is output under it with the name ``<data section name>_Shot<number>_<description>.html``. The HTML resources referenced by the HTML dump (such as style sheets and images) are also output to the same directory, so if you save this directory, the display can be checked in the same way in any environment.

If the dump directory already exists, it is backed up with the name ``<dump directory name>_bk``. For specifying the dump directory and suppressing the backup, see :ref:`Request Unit Test Settings (Web Application) <request_unit_test_setting_web>`.

.. tip::

  If the HTML check is enabled, the testing framework automatically checks the output HTML using the :ref:`HTML Check Tool <html_check_tool>`. If there is a violation such as a syntax error, an exception corresponding to the violation is thrown, and the test shot fails. For how to enable or disable it, see :ref:`Request Unit Test Settings (Web Application) <request_unit_test_setting_web>`.
