.. _deal_unit_test_rest:

Subfunction Unit Test (RESTful Web Service)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

The subfunction unit test of a RESTful web service sends the multiple requests that make up one subfunction in sequence within one test method, and verifies that the subfunction as a whole is processed as expected.

In RESTful web services, a subfunction is almost always completed by one request. If one request corresponds to one subfunction in this way, there is no need to perform the subfunction unit test.

If one subfunction is made up of multiple requests, the subfunction unit test can be performed by sending the requests in sequence within one test method.

How to use
--------------------------------------------------

How to create the test class and how to run the test are the same as in :ref:`Request Unit Test (RESTful Web Service) <request_unit_test_rest>`. Test data is described according to :ref:`How to Write Test Data <testdata_notation>`.

Create a test method
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Send the requests that make up one subfunction in sequence within one test method.

The following example gets the project to be updated, creates a form for the update from the obtained information, executes the update, gets the updated project again, and verifies that it has been updated as expected.

.. code-block:: java

  @Test
  void projectUpdateSubfunction() {
      String message1 = "Get the target of the update";
      RestMockHttpRequest request001 = support.get("/projects?projectName=Project001");
      HttpResponse response001 = support.sendRequest(request001);
      support.assertStatusCode(message1, HttpResponse.Status.OK, response001);
      // Create a form for the update using the obtained target of the update
      Project project = parseProject(response001).setProjectName("Project888");
      ProjectUpdateForm updateForm = new ProjectUpdateForm(project);

      String message2 = "Update the project";
      RestMockHttpRequest updateRequest = support.put("/projects").setBody(updateForm);
      HttpResponse updateResponse = support.sendRequest(updateRequest);
      support.assertStatusCode(message2, HttpResponse.Status.OK, updateResponse);

      String message3 = "The obtained project matches the updated contents";
      RestMockHttpRequest request888 = support.get("/projects?projectName=Project888");
      HttpResponse response888 = support.sendRequest(request888);
      support.assertStatusCode(message3, HttpResponse.Status.OK, response888);
      assertProjectEquals(project, parseProject(response888));
  }

``parseProject`` and ``assertProjectEquals`` are helper methods prepared in the test class.

In this example, a project is built from the response received by the first ``get`` and set in the body of the ``put``. In this way, values of preceding responses are passed to the next request within the test method.

.. tip::

  When values returned by the server in a response, such as a session ID or CSRF token, are carried over by the same procedure every time, the carry-over processing can be registered in the component configuration file. For the configuration method, see :ref:`Subfunction Unit Test Settings (RESTful Web Service) <deal_unit_test_setting_rest>`.
