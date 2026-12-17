.. _standard_usage:

Using JUnit 5
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
The testing framework is built on the premise of JUnit 4, and classes such as :java:extdoc:`TestSupport <nablarch.test.TestSupport>` that implement the functions required for testing (hereinafter referred to as "support classes") are designed to be inherited by test classes. Since the pre-processing and post-processing of the support classes run on JUnit 4 annotations, they do not work even if a JUnit 5 test class inherits them.

For this reason, the testing framework provides Extensions for JUnit 5. When a composed annotation corresponding to the support class to be used is added to the test class, the Extension class creates an instance of the support class and injects it into a field of the test class. Since the test class does not inherit the support class, tests can be written in combination with functions provided by JUnit 5, such as parameterized tests. An Extension class and a composed annotation are provided for each support class.

Write new tests in JUnit 5. The blank project is also configured to use JUnit 5 and these Extensions. For existing test assets written in JUnit 4, see :ref:`Using JUnit 4 <junit4_support>`.

.. image:: images/standard_usage/extension_class.png
  :scale: 100

This page does not describe how to set up JUnit 5 itself or how to write tests. See the `official user guide (external site) <https://junit.org/junit5/docs/5.11.0/user-guide/>`_.

.. tip::

  Composed annotations are a function provided by JUnit 5 that combines the settings of multiple annotations into another single annotation. For details, see `"2.1.1. Meta-Annotations and Composed Annotations" in the official user guide (external site) <https://junit.org/junit5/docs/5.11.0/user-guide/#writing-tests-meta-annotations>`_.

.. _standard_usage-extension_list:

List of Extension classes and composed annotations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The support classes and their corresponding Extension classes and composed annotations are shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 34,33,33

  * - Support class
    - Extension class
    - Composed annotation
  * - :java:extdoc:`TestSupport <nablarch.test.TestSupport>`
    - :java:extdoc:`TestSupportExtension <nablarch.test.junit5.extension.TestSupportExtension>`
    - :java:extdoc:`NablarchTest <nablarch.test.junit5.extension.NablarchTest>`
  * - :java:extdoc:`BatchRequestTestSupport <nablarch.test.core.batch.BatchRequestTestSupport>`
    - :java:extdoc:`BatchRequestTestExtension <nablarch.test.junit5.extension.batch.BatchRequestTestExtension>`
    - :java:extdoc:`BatchRequestTest <nablarch.test.junit5.extension.batch.BatchRequestTest>`
  * - :java:extdoc:`DbAccessTestSupport <nablarch.test.core.db.DbAccessTestSupport>`
    - :java:extdoc:`DbAccessTestExtension <nablarch.test.junit5.extension.db.DbAccessTestExtension>`
    - :java:extdoc:`DbAccessTest <nablarch.test.junit5.extension.db.DbAccessTest>`
  * - :java:extdoc:`EntityTestSupport <nablarch.test.core.db.EntityTestSupport>`
    - :java:extdoc:`EntityTestExtension <nablarch.test.junit5.extension.db.EntityTestExtension>`
    - :java:extdoc:`EntityTest <nablarch.test.junit5.extension.db.EntityTest>`
  * - :java:extdoc:`BasicHttpRequestTestTemplate <nablarch.test.core.http.BasicHttpRequestTestTemplate>`
    - :java:extdoc:`BasicHttpRequestTestExtension <nablarch.test.junit5.extension.http.BasicHttpRequestTestExtension>`
    - :java:extdoc:`BasicHttpRequestTest <nablarch.test.junit5.extension.http.BasicHttpRequestTest>`
  * - :java:extdoc:`HttpRequestTestSupport <nablarch.test.core.http.HttpRequestTestSupport>`
    - :java:extdoc:`HttpRequestTestExtension <nablarch.test.junit5.extension.http.HttpRequestTestExtension>`
    - :java:extdoc:`HttpRequestTest <nablarch.test.junit5.extension.http.HttpRequestTest>`
  * - :java:extdoc:`RestTestSupport <nablarch.test.core.http.RestTestSupport>`
    - :java:extdoc:`RestTestExtension <nablarch.test.junit5.extension.http.RestTestExtension>`
    - :java:extdoc:`RestTest <nablarch.test.junit5.extension.http.RestTest>`
  * - :java:extdoc:`SimpleRestTestSupport <nablarch.test.core.http.SimpleRestTestSupport>`
    - :java:extdoc:`SimpleRestTestExtension <nablarch.test.junit5.extension.http.SimpleRestTestExtension>`
    - :java:extdoc:`SimpleRestTest <nablarch.test.junit5.extension.http.SimpleRestTest>`
  * - :java:extdoc:`IntegrationTestSupport <nablarch.test.core.integration.IntegrationTestSupport>`
    - :java:extdoc:`IntegrationTestExtension <nablarch.test.junit5.extension.integration.IntegrationTestExtension>`
    - :java:extdoc:`IntegrationTest <nablarch.test.junit5.extension.integration.IntegrationTest>`
  * - :java:extdoc:`MessagingReceiveTestSupport <nablarch.test.core.messaging.MessagingReceiveTestSupport>`
    - :java:extdoc:`MessagingReceiveTestExtension <nablarch.test.junit5.extension.messaging.MessagingReceiveTestExtension>`
    - :java:extdoc:`MessagingReceiveTest <nablarch.test.junit5.extension.messaging.MessagingReceiveTest>`
  * - :java:extdoc:`MessagingRequestTestSupport <nablarch.test.core.messaging.MessagingRequestTestSupport>`
    - :java:extdoc:`MessagingRequestTestExtension <nablarch.test.junit5.extension.messaging.MessagingRequestTestExtension>`
    - :java:extdoc:`MessagingRequestTest <nablarch.test.junit5.extension.messaging.MessagingRequestTest>`

Prerequisites
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
To use JUnit 5, ``maven-surefire-plugin`` must be 2.22.0 or later.

How to use
--------------------------------------------------

Add the dependencies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The Extension classes and composed annotations are provided by ``nablarch-testing-junit5``. Add this module and JUnit 5 itself to the dependencies with the ``test`` scope. To align the versions of the JUnit 5 artifacts, import ``org.junit:junit-bom`` into ``dependencyManagement``.

.. code-block:: xml

  <dependencyManagement>
    <dependencies>
      ...

      <!-- Import the bom provided by JUnit to align the versions -->
      <dependency>
        <groupId>org.junit</groupId>
        <artifactId>junit-bom</artifactId>
        <version>5.11.0</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>

  <dependencies>
    ...

    <dependency>
      <groupId>com.nablarch.framework</groupId>
      <artifactId>nablarch-testing-junit5</artifactId>
      <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <scope>test</scope>
    </dependency>
  </dependencies>

.. tip::

  ``nablarch-testing-junit5`` depends on ``nablarch-testing``. By adding it, the APIs provided by the :ref:`testing framework <testing_framework_about>` can also be used.

  However, ``nablarch-testing-rest``, which is required by :java:extdoc:`RestTestExtension <nablarch.test.junit5.extension.http.RestTestExtension>` and :java:extdoc:`SimpleRestTestExtension <nablarch.test.junit5.extension.http.SimpleRestTestExtension>`, is specified as ``optional`` and is not resolved transitively. When using these, add the dependency separately by referring to :ref:`Request Unit Test Settings (RESTful Web Service) <request_unit_test_setting_rest>`.

.. _standard_usage-inject:

Configure the composed annotation on the test class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Configure the composed annotation corresponding to the support class to be used on the test class, and declare an instance field of that class type. An implementation example using :java:extdoc:`TestSupport <nablarch.test.TestSupport>` is shown below.

.. code-block:: java

  // 1. Configure the corresponding composed annotation on the test class
  @NablarchTest
  class YourTest {
      // 2. Declare the support class to be used as a field of the test class
      TestSupport support;

      @Test
      void test() {
          ...
          // 3. Use it in the test
          Map<String, String> map = support.getMap(sheetName, id);
          ...
      }
  }

When the composed annotation :java:extdoc:`NablarchTest <nablarch.test.junit5.extension.NablarchTest>` is configured on the test class, :java:extdoc:`TestSupportExtension <nablarch.test.junit5.extension.TestSupportExtension>` is applied to the test class. The Extension class creates an instance of :java:extdoc:`TestSupport <nablarch.test.TestSupport>` before the test is executed and injects it into the field of the test class.

All fields declared with a type to which the created instance can be assigned are subject to injection. The field may have any visibility, and fields declared in a superclass are also subject to injection. If there are multiple matching fields, the same instance is assigned to all of them. If there are none, nothing is injected. If a target field already has a value, the Extension class throws ``IllegalStateException`` and the test fails. Fields of broad types to which the support class can be assigned, such as the ``Object`` type, are also subject to injection, so do not declare them in the test class.

.. _standard_usage-base_uri:

Use BasicHttpRequestTestTemplate
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Only when using :java:extdoc:`BasicHttpRequestTestTemplate <nablarch.test.core.http.BasicHttpRequestTestTemplate>`, specify ``baseUri`` in the composed annotation :java:extdoc:`BasicHttpRequestTest <nablarch.test.junit5.extension.http.BasicHttpRequestTest>`. Except for specifying ``baseUri``, the procedure is the same as :ref:`Configure the composed annotation on the test class <standard_usage-inject>`.

.. code-block:: java

  // 1. Specify baseUri of BasicHttpRequestTest
  @BasicHttpRequestTest(baseUri = "/test/")
  class YourTest {
      // 2. BasicHttpRequestTestTemplate is injected in the same way as the others
      BasicHttpRequestTestTemplate support;

      @Test
      void test() {
          support.execute();
      }
  }

The specified value becomes the value returned by the ``getBaseUri()`` method of :java:extdoc:`AbstractHttpRequestTestTemplate <nablarch.test.core.http.AbstractHttpRequestTestTemplate>`.

Apply Extension classes with RegisterExtension
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Extension classes can also be applied with JUnit 5's ``RegisterExtension`` instead of a composed annotation. The only Extension class that cannot be applied with ``RegisterExtension`` is :java:extdoc:`BasicHttpRequestTestExtension <nablarch.test.junit5.extension.http.BasicHttpRequestTestExtension>`. Since this Extension class reads ``baseUri`` from the composed annotation :java:extdoc:`BasicHttpRequestTest <nablarch.test.junit5.extension.http.BasicHttpRequestTest>`, it can only be applied with the composed annotation.

.. code-block:: java

  class YourTest {
      // 1. Use RegisterExtension on a static field
      @RegisterExtension
      static TestSupportExtension extension = new TestSupportExtension();

      // 2. Declare an instance field of the support class
      TestSupport support;

      @Test
      void test() {
          // 3. Use support in the test
          ...
      }
  }

.. important::

  When using ``RegisterExtension``, always declare it on a ``static`` field. If it is declared on an instance field, processing such as ``beforeAll`` and ``afterAll`` is not executed, and the Extension class does not work correctly.

.. tip::

  For ``RegisterExtension``, see `"5.2.2. Programmatic Extension Registration" in the official user guide (external site) <https://junit.org/junit5/docs/5.11.0/user-guide/#extensions-registration-programmatic>`_.

.. _standard_usage-extension:

Expansion example
--------------------------------------------------
To add a custom extension by inheriting a support class, perform the following three steps. The same applies when migrating an existing custom extension class written in JUnit 4 to JUnit 5.

#. Create a custom extension class by inheriting the support class
#. Create an Extension class that inherits the Extension class corresponding to the parent class and creates an instance of the custom extension class
#. Apply the created Extension class to the test class with the ``ExtendWith`` annotation

In addition, creating a composed annotation that passes ``baseUri``, implementing pre-processing and post-processing, and reproducing JUnit 4's ``TestRule`` can also be handled by the Extension class for the custom extension.

Create a custom extension class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Inherit the support class. An implementation example of extending :java:extdoc:`TestSupport <nablarch.test.TestSupport>` is shown below.

.. code-block:: java

  public class CustomTestSupport extends TestSupport {
      // Implement so that the Class object of the test class can be passed to the TestSupport constructor
      public CustomTestSupport(Class<?> testClass) {
          super(testClass);
      }

      // Implement custom extension methods
  }

Support classes basically receive the ``Class`` object of the test class when an instance is created. Therefore, define a constructor that receives the ``Class`` object in the custom extension class as well.

Create an Extension class for the custom extension
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Inherit the Extension class corresponding to the parent class. Since the example in the previous section inherits :java:extdoc:`TestSupport <nablarch.test.TestSupport>`, the corresponding Extension class is :java:extdoc:`TestSupportExtension <nablarch.test.junit5.extension.TestSupportExtension>`.

.. code-block:: java

  public class CustomTestSupportExtension extends TestSupportExtension {

      // Override createSupport() and implement it to return an instance of the custom extension class
      @Override
      protected TestEventDispatcher createSupport(Object testInstance, ExtensionContext context) {
          return new CustomTestSupport(testInstance.getClass());
      }
  }

Override the ``createSupport()`` method and implement it to return an instance of the custom extension class. The instance returned by this method is stored in the instance field ``support`` of type :java:extdoc:`TestEventDispatcher <nablarch.test.event.TestEventDispatcher>`, which is defined in :java:extdoc:`TestEventDispatcherExtension <nablarch.test.junit5.extension.event.TestEventDispatcherExtension>`, the superclass of all Extension classes. Since this field is ``protected``, it can be referenced from subclasses.

Apply it to the test class with ExtendWith
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Apply the created Extension class for the custom extension to the test class with the ``ExtendWith`` annotation.

.. code-block:: java

  ...
  import org.junit.jupiter.api.extension.ExtendWith;

  // 1. Apply the Extension class for the custom extension to the test class with ExtendWith
  @ExtendWith(CustomTestSupportExtension.class)
  class YourTest {
      // 2. Declare the custom extension class as an instance field
      CustomTestSupport support;

      @Test
      void test() {
          // 3. Use the custom extension class in the test
          support.customMethod();
      }
  }

Create a composed annotation that passes baseUri
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When extending :java:extdoc:`BasicHttpRequestTestTemplate <nablarch.test.core.http.BasicHttpRequestTestTemplate>` or :java:extdoc:`AbstractHttpRequestTestTemplate <nablarch.test.core.http.AbstractHttpRequestTestTemplate>`, ``baseUri`` must be passed to the instance of the custom extension class. Since ``ExtendWith`` cannot pass parameters, also create a custom composed annotation.

First, create a custom extension class that receives the test class and ``baseUri`` in its constructor.

.. code-block:: java

  public class CustomHttpRequestTestSupport extends BasicHttpRequestTestTemplate {
      private final String baseUri;

      // Implement so that baseUri can be passed from outside
      public CustomHttpRequestTestSupport(Class<?> testClass, String baseUri) {
          super(testClass);
          this.baseUri = baseUri;
      }

      @Override
      protected String getBaseUri() {
          return baseUri;
      }
  }

Next, create a composed annotation that can pass ``baseUri``.

.. code-block:: java

  import org.junit.jupiter.api.extension.ExtendWith;

  import java.lang.annotation.ElementType;
  import java.lang.annotation.Retention;
  import java.lang.annotation.RetentionPolicy;
  import java.lang.annotation.Target;

  @Retention(RetentionPolicy.RUNTIME)
  @Target(ElementType.TYPE)
  // Specify the Extension class for the custom extension that is created next
  @ExtendWith(CustomHttpRequestTestExtension.class)
  public @interface CustomHttpRequestTest {
      // Declare so that baseUri can be passed
      String baseUri();
  }

Then, create the Extension class for the custom extension that is specified in ``ExtendWith``.

.. code-block:: java

  public class CustomHttpRequestTestExtension extends BasicHttpRequestTestExtension {

      @Override
      protected TestEventDispatcher createSupport(Object testInstance, ExtensionContext context) {
          // Get the annotation information from the test class
          CustomHttpRequestTest annotation = findAnnotation(testInstance, CustomHttpRequestTest.class);
          // Pass the baseUri information to the constructor of the custom extension class
          return new CustomHttpRequestTestSupport(testInstance.getClass(), annotation.baseUri());
      }
  }

``findAnnotation(Object, Class)`` gets the information of an annotation configured on the test class. Use it to pass the ``baseUri`` value to the custom extension class. Only annotations configured directly on the test class can be obtained. Annotations configured on a superclass and annotations configured indirectly through other annotations cannot be obtained.

Finally, configure the created composed annotation on the test class.

.. code-block:: java

  // Configure the custom composed annotation on the test class (also configure baseUri)
  @CustomHttpRequestTest(baseUri = "/custom/")
  class YourTest {
      // Declare the custom extension class as a field
      CustomHttpRequestTestSupport support;

      @Test
      void test() {
          // Use the custom extension class in the test
          support.customMethod();
      }
  }

Implement pre-processing and post-processing
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In an Extension class for a custom extension, pre-processing and post-processing of tests can be implemented by overriding four methods: ``beforeAll``, ``afterAll``, ``beforeEach``, and ``afterEach``. ``beforeAll`` and ``afterAll`` are executed for the entire test class, and ``beforeEach`` and ``afterEach`` are executed for each test method.

.. code-block:: java

  @Override
  public void beforeAll(ExtensionContext context) {
      // Always execute the superclass method first
      super.beforeAll(context);

      // Implement custom pre-processing
      ...
  }

.. important::

  When overriding, always execute the same method of the superclass. Otherwise, the pre-processing and post-processing defined in the superclass are not called.

Reproduce JUnit 4's TestRule
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
If a custom extension class uses JUnit 4's ``org.junit.rules.TestRule``, it can be reproduced in JUnit 5 as well. However, since JUnit 5 cannot handle ``TestRule`` as it is, the reproduction is subject to the constraints described later.

.. important::

  If JUnit 5 has an equivalent function, use the JUnit 5 function instead of porting the ``TestRule``. The constraints described later originate from the mechanism that reproduces ``TestRule``, so they do not apply if it is replaced with a JUnit 5 function.

  .. list-table::
    :header-rows: 1
    :class: white-space-normal

    * - JUnit 4
      - JUnit 5
    * - ``Timeout``
      - ``@Timeout``
    * - ``TemporaryFolder``
      - ``@TempDir``
    * - ``ExpectedException``
      - ``assertThrows``
    * - ``ExternalResource``
      - A pair of ``BeforeEachCallback`` and ``AfterEachCallback``

For example, assume the following custom extension class.

.. code-block:: java

  import org.junit.Rule;
  import org.junit.rules.TestRule;

  public class CustomTestSupport extends TestSupport {
      // Uses JUnit 4's TestRule (CustomRule is a TestRule implementation created in the project)
      @Rule
      public TestRule customRule = new CustomRule();

      public CustomTestSupport(Class<?> testClass) {
          super(testClass);
      }
  }

In this case, override the ``resolveTestRules()`` method in the Extension class for the custom extension and implement it to return a list of the ``TestRule`` objects to be reproduced.

.. code-block:: java

  public class CustomTestSupportExtension extends TestSupportExtension {

      @Override
      protected TestEventDispatcher createSupport(Object testInstance, ExtensionContext context) {
          return new CustomTestSupport(testInstance.getClass());
      }

      // 1. Override the resolveTestRules method
      @Override
      protected List<TestRule> resolveTestRules() {
          // 2. Return the list of TestRule objects defined in the custom extension class
          return Collections.singletonList(((CustomTestSupport) support).customRule);
      }
  }

When multiple ``TestRule`` objects are returned, the earlier a rule appears in the list, the further inside it is applied; the last one is the outermost. This is the same order as JUnit 4's ``RunRules``. Since the ``TestRule`` objects used internally by the testing framework are returned by another method, there is no need to base the list on the one returned by ``resolveTestRules()`` of the superclass.

.. warning::

  In the following five cases, ``TestRule`` does not work in the same way as in JUnit 4. The reproduction mechanism does not detect these cases and does not throw an exception, so the difference in behavior is hard to notice.

  * **Order with @BeforeEach and @AfterEach**

    * The pre-processing of ``TestRule`` is executed after ``@BeforeEach``, and the post-processing is executed before ``@AfterEach`` (in JUnit 4, they were outside ``@Before`` and ``@After``). This is because ``TestRule`` wraps only the execution of the test method and does not include ``@BeforeEach`` and ``@AfterEach``.

  * **When @BeforeEach fails**

    * Neither the pre-processing nor the post-processing of ``TestRule`` is executed. If releasing resources is left to ``TestRule``, resources are leaked only in this case.

  * **Using Timeout together with DbAccessTestExtension**

    * When ``Timeout`` is used together with :java:extdoc:`DbAccessTestExtension <nablarch.test.junit5.extension.db.DbAccessTestExtension>`, the test body cannot access the database. ``Timeout`` executes the test body in a separate thread, but the database connection and transaction are bound to the original thread, so they cannot be obtained from the test body. If the exception thrown when obtaining them is caught, the test succeeds even in this state. For the same reason, values bound to ``ThreadLocal`` in ``@BeforeEach`` or elsewhere are not visible from the test body either.

  * **DynamicTest generated by @TestFactory**

    * The test is executed without ``TestRule`` being applied.

  * **Test classes that use @Nested**

    * ``TestRule`` objects retrieved from the custom extension class do not work correctly. This is because the Extension instance is shared between the outer class and the nested class, and the ``support`` field is overwritten by the instance created later. Do not use ``@Nested`` in test classes to which an Extension class is applied.

  Note that a ``TestRule`` that does not call ``base.evaluate()`` (skip type) and a ``TestRule`` that calls it two or more times (retry type) cannot be used. These can be noticed because the test fails with an exception.

  The full list of which ``TestRule`` objects can be used and their constraints is in the Javadoc of :java:extdoc:`TestEventDispatcherExtension <nablarch.test.junit5.extension.event.TestEventDispatcherExtension>`.
