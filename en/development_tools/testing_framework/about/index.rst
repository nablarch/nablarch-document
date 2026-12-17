.. _testing_framework_about:

What Is the Testing Framework
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

.. _testing_framework_about-overview:

Overall picture
--------------------------------------------------
The testing framework is a JUnit-based framework that enables testing of Nablarch applications at three levels of granularity: class unit test, request unit test, and subfunction unit test. A class unit test is performed per class, a request unit test per request, and a subfunction unit test per business unit that spans multiple requests. The testing framework also provides APIs specific to Nablarch applications, such as transaction control and setting of the system date and time.

The testing framework has the following features.

Testing through the same path as production
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Since a request unit test is executed through the handler queue of Nablarch Application Framework, it can be tested through the same path as production, except for environmental differences. Since verification through a production-equivalent path is possible from the unit test stage, problems caused by the path can be found early without waiting for the integration test or production operation.

Test code is routine and minimal
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Since the testing framework provides the test logic, such as setting up test data and asserting against expected values, users only need to declaratively write test data, such as preparation data for the database and expected test results, in files separate from the test code. Since the test code is limited to routine code that calls the test target, the amount of implementation does not easily increase even when tests are added. Mission-critical systems targeted by Nablarch have many tables and items, and the patterns of test data tend to be numerous. Therefore, being able to separate test data from test code is essential for efficiently preparing and maintaining a large number of tests.

Choosing the test data format according to the purpose
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Test data can be written in either Excel format, which is easy for people to edit, or YAML format, a text format that is easy for AI agents to handle, and the two formats can be converted to each other. The same test data assets can be used without waste both when developers review and edit them and when AI agents automatically generate and analyze them. The notation of both formats is described in :ref:`How to Write Test Data <testdata_notation>`, and the conversion between the formats is described in :ref:`Test Data Conversion Tool <testdata_converter>`.

Making use of familiar JUnit coding as is
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The testing framework runs on JUnit, and the functions provided by JUnit, such as annotations, assert methods, and Matcher classes, can be used as is. Since there is no need to learn a new dedicated notation, the testing framework can be introduced with a low learning cost.

Test methods are created using JUnit annotations. Add the ``@Test`` annotation to the method that describes the process to be tested.

.. code-block:: java

  import org.junit.jupiter.api.Test;

  class SampleTest {

      @Test
      void testSomething() {
          // Test process
      }
  }

.. tip::

  Annotations such as ``@BeforeEach`` and ``@AfterEach`` can also be used. With these annotations, common processes such as acquiring and releasing resources can be performed before and after a test method.

.. _testing_framework_about-test_types:

Types of tests
--------------------------------------------------
Class unit test, request unit test, and subfunction unit test differ in test scope and execution method. The differences are as follows.

* **Class unit test**

  * Tests a single class (entity or component). Executed automatically with JUnit

* **Request unit test**

  * Tests one request through the handler queue. Testing can be performed in a configuration close to production. Executed automatically with JUnit

* **Subfunction unit test**

  * Tests a business flow that spans multiple requests. The execution method depends on the processing architecture, and the test is performed by manual operation or executed automatically with JUnit. Manual operation requires deployment to the application server, and the evidence is screen hard copies and DB dumps

The execution method of the subfunction unit test differs as follows, depending on the target processing architecture.

* For a web application, deploy the test target to the application server and perform the subfunction unit test by operating it manually
* For a web application that uses HTTP send message or sending synchronous message, perform the test by manual operation in the same way as a web application. The mockup class provided by the testing framework returns response messages in place of the external system
* For a RESTful web service, a Nablarch batch application, message receiving in messaging with MOM, and messaging using tables as queues, the subfunction unit test can be executed automatically with JUnit by running request unit tests consecutively

.. _testing_framework_about-test_type_names:

Of the three types of tests, the request unit test is divided into the following six types, depending on the target processing architecture.

* :ref:`Request Unit Test (Web Application) <request_unit_test_web>`

  * Test per HTTP request (thin client). Rich clients such as Ajax are not supported

* :ref:`Request Unit Test (RESTful Web Service) <request_unit_test_rest>`

  * Test per REST API request

* :ref:`Request Unit Test (HTTP Messaging) <request_unit_test_http_messaging>`

  * Test that covers sending a message over HTTP through receiving the response, per request

* :ref:`Request Unit Test (Nablarch Batch Application) <request_unit_test_batch>`

  * Test per batch launch

* :ref:`Request Unit Test (Messaging with MOM) <request_unit_test_mom>`

  * Test that covers receiving a request message or sending synchronous message by MOM, per request

* :ref:`Request Unit Test (Messaging Using Tables as Queues) <request_unit_test_db_queue>`

  * Test that targets unprocessed records in a table, performed in the same way as for a Nablarch batch application

.. important::

  The testing framework does not support :ref:`Jakarta Batch-compliant Batch Application <jsr352_batch>`. Such applications are tested by methods other than the testing framework, such as using `JUnit (external site) <https://junit.org/junit5/>`_ directly.

.. important::

  Applications that use the multi-thread function are also not supported by the testing framework. Test them by methods other than the testing framework, such as integration testing.

.. _testing_framework_about-operating_environment:

Supported JUnit versions
--------------------------------------------------
The testing framework is used with JUnit 5. For setup and configuration, see :ref:`Using JUnit 5 <standard_usage>`. If you already have test assets written in JUnit 4, see :ref:`Using JUnit 4 <junit4_support>`.

.. _testing_framework_about-architecture:

Architecture
--------------------------------------------------
A test class uses the support classes provided by the testing framework by injecting them. Since the support classes input the preparation data written in the test data and compare the results with the expected values, only the test procedure is written in the test class. How the class under test is called depends on the type of test. In a class unit test, the test class calls the class under test directly. In a request unit test, the support class sends a request to Nablarch Application Framework, and the class under test is called through the handler queue, so it can be tested through the same path as production. The component configuration file read by Nablarch Application Framework at this time is prepared in :ref:`Prepare the component configuration file for testing <testing_framework_introduction-test_component_config>`.

.. image:: images/index/architecture_components.png
  :scale: 100

The inheritance relationships of the support classes provided by the testing framework are shown below for each type of test. The test class uses an instance of a support class that is injected into it.

.. image:: images/index/test_support_class_unit.png
  :scale: 100

.. image:: images/index/test_support_class_request_http.png
  :scale: 100

.. image:: images/index/test_support_class_request_standalone.png
  :scale: 100
