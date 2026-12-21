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
Since a request unit test is executed through the handler queue of Nablarch Application Framework, the application can be tested through the same path as in production, except for environmental differences. Since verification through a production-equivalent path is possible from the unit test stage, problems caused by the path can be found early without waiting for the integration test or production operation.

Test code is routine and minimal
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Since the testing framework provides the test logic, such as setting up test data and asserting against expected values, users only need to declaratively write test data, such as preparation data for the database and expected test results, in files separate from the test code. Since the test code is limited to routine code that calls the test target, the amount of test code grows little even when tests are added. Mission-critical systems targeted by Nablarch have many tables and data items, and tend to need many test data patterns. Therefore, being able to separate test data from test code is essential for efficiently preparing and maintaining a large number of tests.

Choosing the test data format according to the purpose
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Test data can be written in either Excel format, which is easy for people to edit, or YAML format, a text format that is easy for AI agents to handle, and the two formats can be converted to each other. The same test data assets can be put to full use both when developers review and edit them and when AI agents automatically generate and analyze them. The notation of both formats is described in :ref:`How to Write Test Data <testdata_notation>`, and the conversion between the formats is described in :ref:`Test Data Conversion Tool <testdata_converter>`.

Making use of familiar JUnit coding as is
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The testing framework runs on JUnit, and the functions provided by JUnit, such as annotations, assert methods, and Matcher classes, can be used as is. Since there is no need to learn a new dedicated notation, the testing framework can be introduced with a low learning cost.

Test methods are created using JUnit annotations. Add the ``@Test`` annotation to the method in which the process to be tested is written.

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
Class unit test, request unit test, and subfunction unit test differ in test scope and in how they are run. The differences are as follows.

* **Class unit test**

  * Tests a single class (entity or component). Executed automatically with JUnit

* **Request unit test**

  * Tests one request through the handler queue. Testing can be performed in a configuration close to production. Executed automatically with JUnit

* **Subfunction unit test**

  * Tests a business flow that spans multiple requests. How the test is run depends on the processing architecture: it is performed by manual operation or executed automatically with JUnit. Manual operation requires deployment to the application server, and the evidence consists of screenshots and DB dumps

How the subfunction unit test is run depends on the target processing architecture, as follows.

* For a web application, deploy the test target to the application server and perform the subfunction unit test by operating it manually
* For a web application that uses HTTP send message or sending synchronous message, perform the test by manual operation in the same way as a web application. The mockup class provided by the testing framework returns response messages in place of the external system
* For a RESTful web service, a Nablarch batch application, message receiving in messaging with MOM, and messaging using tables as queues, the subfunction unit test can be executed automatically with JUnit by running request unit tests consecutively

.. _testing_framework_about-test_type_names:

Request unit tests, one of the three types of tests, are divided into the following six types according to the target processing architecture.

* :ref:`Request Unit Test (Web Application) <request_unit_test_web>`

  * Test per HTTP request (thin client). Rich clients such as Ajax are not supported

* :ref:`Request Unit Test (RESTful Web Service) <request_unit_test_rest>`

  * Test per REST API request

* :ref:`Request Unit Test (HTTP Messaging) <request_unit_test_http_messaging>`

  * Test of everything from sending a message over HTTP to receiving the response, performed per request

* :ref:`Request Unit Test (Nablarch Batch Application) <request_unit_test_batch>`

  * Test per batch launch

* :ref:`Request Unit Test (Messaging with MOM) <request_unit_test_mom>`

  * Test of receiving a request message or sending synchronous message by MOM, performed per request

* :ref:`Request Unit Test (Messaging Using Tables as Queues) <request_unit_test_db_queue>`

  * Test that targets unprocessed records in a table, performed in the same way as for a Nablarch batch application

.. important::

  The testing framework does not support :ref:`Jakarta Batch-compliant Batch Application <jsr352_batch>`. Such applications are tested by means other than the testing framework, such as using `JUnit (external site) <https://junit.org/junit5/>`_ directly.

.. important::

  Applications that use multi-threading are also not supported by the testing framework. Test them by means other than the testing framework, such as integration testing.

.. _testing_framework_about-operating_environment:

Supported JUnit versions
--------------------------------------------------
The testing framework is used with JUnit 5. For setup and configuration, see :ref:`Using JUnit 5 <standard_usage>`. If you already have test assets written in JUnit 4, see :ref:`Using JUnit 4 <junit4_support>`.

.. _testing_framework_about-architecture:

Architecture
--------------------------------------------------
A test class uses the support classes provided by the testing framework, which are injected into it. Since the support classes insert the preparation data written in the test data and compare the results with the expected values, you write only the test procedure in the test class. How the class under test is called depends on the type of test. In a class unit test, the test class calls the class under test directly. In a request unit test, the support class sends a request to Nablarch Application Framework, and the class under test is called through the handler queue, so it is tested through the same path as in production. The component configuration file read by Nablarch Application Framework at this time is prepared in :ref:`Prepare the component configuration file for testing <testing_framework_introduction-test_component_config>`.

.. image:: images/index/architecture_components.png
  :scale: 100

The inheritance relationships of the support classes provided by the testing framework are shown below for each type of test. The test class uses an instance of a support class that is injected into it.

.. image:: images/index/test_support_class_unit.png
  :scale: 100

.. image:: images/index/test_support_class_request_http.png
  :scale: 100

.. image:: images/index/test_support_class_request_standalone.png
  :scale: 100
