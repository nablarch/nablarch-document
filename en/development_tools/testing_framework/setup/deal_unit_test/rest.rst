.. _deal_unit_test_setting_rest:

Subfunction Unit Test Settings (RESTful Web Service)
======================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
In subfunction unit tests of RESTful web services, a session ID or CSRF token that appears in the response to a preceding request is often carried over to the next request. To avoid writing this carry-over in the test code every time, register the carry-over processing as a component. You can choose from the implementations provided by the testing framework, combine several of them, or replace them with your own implementation. For how to implement tests, see :ref:`Subfunction Unit Test (RESTful Web Service) <deal_unit_test_rest>`.

How to use
--------------------------------------------------

Carry over values from the previous response to the next request
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When one subfunction consists of multiple requests, you may want to carry over a value that appeared in the response to a preceding request to the next request to be sent. This carry-over is handled by an implementation class of :java:extdoc:`RequestResponseProcessor <nablarch.test.core.http.RequestResponseProcessor>`, which operates on requests and responses.

Register the implementation class with the name ``defaultProcessor`` in the component configuration file for testing. Once registered, :java:extdoc:`processRequest <nablarch.test.core.http.RequestResponseProcessor.processRequest(nablarch.fw.web.HttpRequest)>` is called immediately before a request is sent to the built-in server, and :java:extdoc:`processResponse <nablarch.test.core.http.RequestResponseProcessor.processResponse(nablarch.fw.web.HttpRequest,nablarch.fw.web.HttpResponse)>` is called immediately after a response is received.

The testing framework provides :java:extdoc:`RequestResponseCookieManager <nablarch.test.core.http.RequestResponseCookieManager>` as an implementation that carries over cookies. This implementation class extracts, from the cookies that appear in the ``Set-Cookie`` header of the response, the one with the name specified in the ``cookieName`` property, and sets it in the ``Cookie`` header of the next request.

.. important::

  ``cookieName`` is a required property. If it is not specified, an exception occurs when the response is processed.

.. code-block:: xml

  <component name="defaultProcessor" class="nablarch.test.core.http.RequestResponseCookieManager">
    <property name="cookieName" value="JSESSIONID"/>
  </component>

:java:extdoc:`NablarchSIDManager <nablarch.test.core.http.NablarchSIDManager>` is also provided as an implementation specialized for the session ID of the :ref:`session store <session_store>` among cookies. This implementation class has ``NABLARCH_SID``, the default cookie name used when the :ref:`Session Variable Store Handler <session_store_handler>` holds the session ID, as the initial value of the cookie name. Therefore, ``cookieName`` does not need to be specified.

If the cookie name of the session ID has been changed from the default, use ``RequestResponseCookieManager`` and specify the cookie name explicitly.

Carry over multiple values together
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
There may be multiple values to carry over, and you may want to use multiple implementation classes of :java:extdoc:`RequestResponseProcessor <nablarch.test.core.http.RequestResponseProcessor>`. In this case, register :java:extdoc:`ComplexRequestResponseProcessor <nablarch.test.core.http.ComplexRequestResponseProcessor>` with the name ``defaultProcessor``, and list the implementation classes to be used in the ``processors`` property.

The listed implementation classes are executed in the described order, both for operations on requests and for operations on responses.

.. code-block:: xml

  <component name="defaultProcessor" class="nablarch.test.core.http.ComplexRequestResponseProcessor">
    <property name="processors">
      <list>
        <component class="nablarch.test.core.http.RequestResponseCookieManager">
          <property name="cookieName" value="JSESSIONID"/>
        </component>
        <component class="nablarch.test.core.http.NablarchSIDManager"/>
        <component class="com.example.test.CSRFTokenManager"/>
      </list>
    </property>
  </component>

Expansion example
--------------------------------------------------

Implement operations on requests and responses
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
If the requirements cannot be met with the implementation classes provided by the testing framework, create your own implementation class. To extend it, implement :java:extdoc:`RequestResponseProcessor <nablarch.test.core.http.RequestResponseProcessor>` and register it with the name ``defaultProcessor``, in the same way as the provided implementation classes.

To pass a value extracted from a previously received response to the next request, the implementation class holds that value as internal state. Since the instance registered as ``defaultProcessor`` is a singleton in the :ref:`system repository <repository>`, the internal state is carried over between multiple test methods unless it is explicitly initialized.

To prevent this, the testing framework calls :java:extdoc:`RequestResponseProcessor#reset <nablarch.test.core.http.RequestResponseProcessor.reset()>` at the start of each test method. To separate the internal state for each test method, write the initialization processing in ``reset()``. If the class has no internal state, or if you want to share the internal state between multiple test methods, ``reset()`` may be a method that does nothing.
