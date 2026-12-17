.. _junit4_support:

Using JUnit 4
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
The testing framework can also be used with JUnit 4. In JUnit 4, the test class inherits a support class such as :java:extdoc:`TestSupport <nablarch.test.TestSupport>` and uses its functions.

Projects that already have test assets written in JUnit 4 can continue to write tests in this way. When writing new tests, write them in JUnit 5 according to :ref:`Using JUnit 5 <standard_usage>`.

How to use
--------------------------------------------------

Dependencies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
There is no need to add JUnit 4 itself. Since ``nablarch-testing`` has ``junit:junit`` 4.13.1 as a dependency with the ``compile`` scope, it is resolved transitively as long as the testing framework is used.

However, in a project that has ``org.junit.jupiter:junit-jupiter`` as a dependency, such as the blank project, add ``org.junit.vintage:junit-vintage-engine`` with the ``test`` scope to execute tests written in JUnit 4. The version is resolved by ``org.junit:junit-bom`` imported into ``dependencyManagement``.

.. code-block:: xml

  <dependency>
    <groupId>org.junit.vintage</groupId>
    <artifactId>junit-vintage-engine</artifactId>
    <scope>test</scope>
  </dependency>

.. important::

  Without ``junit-vintage-engine``, test classes written in JUnit 4 are not executed. The tests do not fail; instead, the build succeeds without a single test being executed.

JUnit Vintage merely executes JUnit 4 tests as JUnit 4. It does not make JUnit 5 functions available in tests written in JUnit 4. For the procedure for migrating to JUnit 5, see the `official migration guide (external site) <https://junit.org/junit5/docs/5.11.0/user-guide/#migrating-from-junit4>`_.

Create a test class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Inherit the support class to be used in the test class. An implementation example using :java:extdoc:`DbAccessTestSupport <nablarch.test.core.db.DbAccessTestSupport>` is shown below.

.. code-block:: java

  import nablarch.test.core.db.DbAccessTestSupport;

  import org.junit.Test;

  public class UserComponentTest extends DbAccessTestSupport {

      @Test
      public void test() {
          // Call the methods of the inherited support class directly
          setUpDb("test");
          // Omitted
      }
  }

All implementation examples in :ref:`Implementing Tests with the Testing Framework <testing_framework_implementation>` are written in JUnit 5. When writing in JUnit 4, instead of annotating the test class with the composed annotation and declaring the field, make the test class inherit the corresponding support class. Also, instead of calling methods via ``support``, call the inherited methods directly. For the correspondence between composed annotations and support classes, see :ref:`List of Extension classes and composed annotations <standard_usage-extension_list>` in :ref:`Using JUnit 5 <standard_usage>`.

In implementation examples using :java:extdoc:`BasicHttpRequestTestTemplate <nablarch.test.core.http.BasicHttpRequestTestTemplate>`, instead of specifying a value in ``baseUri`` of the composed annotation :java:extdoc:`BasicHttpRequestTest <nablarch.test.junit5.extension.http.BasicHttpRequestTest>`, override the ``getBaseUri()`` method to return that value. ``getBaseUri()`` is an abstract method of :java:extdoc:`AbstractHttpRequestTestTemplate <nablarch.test.core.http.AbstractHttpRequestTestTemplate>`, and in JUnit 4 it is implemented in the test class.

.. code-block:: java

  public class UserSearchActionRequestTest extends BasicHttpRequestTestTemplate {

      // Equivalent to baseUri = "/action/management/user/UserSearchAction/" of the composed annotation
      @Override
      protected String getBaseUri() {
          return "/action/management/user/UserSearchAction/";
      }
  }

.. _junit4_support-common_process:

Perform common processing before and after tests
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Implement common processing before and after test execution with JUnit annotations (``@Before``, ``@After``, ``@BeforeClass``, and ``@AfterClass``).

.. important::

  When using ``@BeforeClass`` or ``@AfterClass``, do not create a method in a subclass with the same name as a method in the superclass and with the same annotation. If the same kind of annotation is added to a method with the same name, the superclass method is no longer invoked. When ``TestSub`` in the following example is executed, ``TestSuper#setUpBeforeClass`` is not called.

  .. code-block:: java

    public class TestSuper {
        @BeforeClass
        public static void setUpBeforeClass() {
            System.out.println("super");   // Not called
        }
    }

    public class TestSub extends TestSuper {
        @BeforeClass
        public static void setUpBeforeClass() {
            // Hides the superclass method
        }
    }

.. _junit4_support-no_inheritance:

Use classes of the testing framework without inheriting them
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In JUnit 4, a test class can inherit only one class. If the support class cannot be inherited, for example because another class must be inherited, instantiate the support class and delegate processing to it. Pass the ``Class`` object of the test class itself to the constructor. In this case, transactions are not started and ended automatically, so start and end them explicitly in pre-processing and post-processing.

.. code-block:: java

  public class SampleTest extends AnotherSuperClass {

      private DbAccessTestSupport dbSupport = new DbAccessTestSupport(getClass());

      @Before
      public void setUp() {
          dbSupport.beginTransactions();   // Start transactions
      }

      @After
      public void tearDown() {
          dbSupport.endTransactions();     // End transactions
      }

      @Test
      public void test() {
          dbSupport.setUpDb("test");
          // Omitted (invoke the method under test and receive the return value in actual)
          dbSupport.assertSqlResultSetEquals("Employee search", "test", "expected", actual);
      }
  }
