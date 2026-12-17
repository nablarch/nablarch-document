.. _deal_unit_test_web:

Subfunction Unit Test (Web Application)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

The subfunction unit test of a web application is performed by deploying the application to be tested to an application server and operating the screens manually.

If the subfunction uses sending synchronous message, use the mockup class provided by the testing framework. For details, see :ref:`Subfunction Unit Test (Messaging with MOM) <deal_unit_test_mom>`. If the subfunction uses HTTP send message, see :ref:`Subfunction Unit Test (HTTP Messaging) <deal_unit_test_http_messaging>`.

How to use
--------------------------------------------------

Repeat the following procedure for each test to be performed. If the double submission prevention function is used, also check its behavior.

Prepare the test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Do the following to prepare the test.

* Insert data into the database.
* Deploy the application.
* Start the application server.

Perform the test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Operate the application according to the predefined test contents.

.. tip::
  Among the evidence, the DB dump from before the test execution is required, so obtain it before performing the test.

Obtain evidence of the test results
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Obtain the following evidence.

* Screen hard copies
* DB dumps (before and after the test execution)

Check the double submission prevention function
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
What the subfunction unit test checks is the client-side behavior of the double submission prevention function. For how to check the server-side behavior, and why the checks are divided between the request unit test and the subfunction unit test, see :ref:`Set the token of the double submission prevention function <how_to_set_token_in_request_unit_test>`.

Perform this check separately from the test, with the following procedure.

* Start the application server in debug mode.
* Set a breakpoint in the processing of the action corresponding to the request to be tested.
* On the screen, select the button that sends the request to be tested.
* While the processing is stopped at the breakpoint, select the same button again, and check that the request is not sent.
