.. _entity_unit_test:

Entity Unit Test (Form Class and Entity Class)
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------

The entity unit test is a class unit test that targets Form classes and Entity classes. Because the testing framework generates the input values, executes validation, and checks the results, you can run tests that cover character types and string lengths just by describing the conditions for each property in the test data.

Create the test class by injecting :java:extdoc:`EntityTestSupport <nablarch.test.core.db.EntityTestSupport>`. Describe the input values, the expected validation messages, and the expected values in the test data, and in the test class, write only test code that calls the methods of the support class. Validation is executed and its results are checked inside the called method.

The main classes and resources covered on this page are shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,45,25

  * - Name
    - Role
    - Creation unit
  * - Test class
    - Specifies a data section and calls the methods of the support class.
    - Create one per class to be tested.
  * - Test data
    - Describes the input values, the expected validation messages, and the expected values.
    - Create one data section per target to be checked.
  * - Class to be tested
    - The Form class or Entity class that is tested.
    - \-
  * - ``EntityTestSupport``
    - Provides methods that generate input values, execute validation, and check the results.
    - \-

.. tip::

  For the responsibilities of Form and Entity, see the responsibility assignment for each processing architecture (:ref:`Responsibility assignment of the web application <application_design>`, :ref:`Responsibility assignment of the Nablarch batch application <nablarch_batch-application_design>`).

The targets checked in the entity unit test are divided into the following six. The targets to be tested and the methods to be used depend on the validation function used by the class to be tested.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 35,35,30

  * - Target to be checked
    - Method to be used
    - Applicable validation function
  * - Single item validation of character type and string length
    - ``testValidateCharsetAndLength``
    - Both
  * - Other single item validation
    - ``testSingleValidation``
    - Both
  * - Setters and getters
    - ``testSetterAndGetter``
    - Both
  * - Correlation validation
    - ``testBeanValidation``
    - :ref:`bean_validation`
  * - Validation method
    - ``testValidateAndConvert``
    - :ref:`nablarch_validation`
  * - Constructor
    - ``testConstructorAndGetter``
    - :ref:`nablarch_validation`

.. important::

  Which validation function is used is determined by the setting of ``validationTestStrategy`` (:ref:`Entity Unit Test Settings <entity_unit_test_setting>`). Calling ``testBeanValidation`` or ``testValidateAndConvert`` when it does not correspond to the configured function throws ``UnsupportedOperationException``. ``testConstructorAndGetter`` does not perform this check, and uses the default constructor if there is no constructor that takes a ``Map`` as an argument. Therefore, no exception is thrown even if it is called for a class configured for Bean Validation.

How to use
--------------------------------------------------

The entity unit test proceeds as follows: create a test class and test data, and then run the test with JUnit. Before running the test, configure the default values of the expected message IDs and the class that generates input values according to :ref:`Entity Unit Test Settings <entity_unit_test_setting>`.

Create a test class
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Create the test class so that it satisfies the following conditions.

* The package is the same as that of the class to be tested.
* The class name is ``<class name to be tested>Test``.
* Set :java:extdoc:`EntityTest <nablarch.test.junit5.extension.db.EntityTest>` on the test class, and declare a field of type :java:extdoc:`EntityTestSupport <nablarch.test.core.db.EntityTestSupport>`.

.. code-block:: java

  package com.example.web.form;   // Same package as the class to be tested

  import nablarch.test.core.db.EntityTestSupport;
  import nablarch.test.junit5.extension.db.EntityTest;
  import org.junit.jupiter.api.Test;

  @EntityTest
  class UserRegistrationFormTest {

      EntityTestSupport support;

      /** Class to be tested. */
      static final Class<?> TARGET_CLASS = UserRegistrationForm.class;

      // Test methods are described later
  }

Create a test method
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
For each target to be checked, the columns to prepare in the test data and the support class method to call are shown below. In the test method, write only code that calls the support class method with the data section name and the ID of the data block. The three targets common to both validation functions are shown first, followed by the three specific to each function.

Test character types and string length
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Most single item validations relate to the character types and string length of the input. For example, a property that has a maximum string length of 50 characters, is required, and allows only full-width katakana needs the following test shots.

* Enter 50 full-width katakana characters, and validation succeeds

  Checks the maximum string length and the character type.

* Enter 51 full-width katakana characters, and validation fails

  Checks the maximum string length.

* Enter 1 full-width katakana character, and validation succeeds

  Checks the minimum string length and the character type.

* Enter an empty string, and validation fails

  Checks the required input.

* Enter a character type that is not allowed, and validation fails

  Checks the character type. A test shot is needed for each character type that is not allowed, such as half-width katakana, half-width alphabetic characters, full-width hiragana, and kanji.

As shown above, the number of test shots per property becomes large.

With this test method, all the required test shots are executed automatically just by describing the conditions of a property in one row. Test data becomes easy to create, and because the conditions are listed in a table, they are also easy to review and maintain.

.. important::

  This test method cannot be used for a Form that holds another Form as a property. In this case, implement the validation test individually. A Form that holds another Form as a property is a parent Form that accesses the property in the format ``<parent Form>.<child Form>.<property name of child Form>``.

Describe the test data as a ``LIST_MAP`` data block, with one row per property. The columns to be used are shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,45,25

  * - Column name
    - Contents
    - Applicable validation function
  * - ``propertyName``
    - The property name to be tested.
    - Both
  * - ``allowEmpty``
    - Whether the property allows no input.
    - Both
  * - ``min``
    - The minimum string length allowed as an input value (optional).
    - Both
  * - ``max``
    - The maximum string length allowed as an input value. Can be omitted for Bean Validation.
    - Both
  * - ``messageIdWhenEmptyInput``
    - The message expected when there is no input (optional).
    - Both
  * - ``messageIdWhenInvalidLength``
    - The message expected when the string length is invalid (optional).
    - Both
  * - ``messageIdWhenNotApplicable``
    - The message expected when the character type is invalid.
    - Both
  * - Character type columns
    - Whether the character type is allowed. Use the name of the character type as is for the column name.
    - Both
  * - ``group``
    - Group of Bean Validation (optional). Specify the class to be used as the group by FQCN. To specify an inner class, separate it with ``$``.
    - Bean Validation
  * - ``interpolateKey_``\ *n*
    - Key name of the pad characters (*n* is a sequential number starting from 1. Optional).
    - Bean Validation
  * - ``interpolateValue_``\ *n*
    - Value of the pad characters (*n* is a sequential number starting from 1. Optional).
    - Bean Validation

.. important::

  Prepare the ``propertyName``, ``allowEmpty``, ``min``, ``max``, and ``messageIdWhenNotApplicable`` columns themselves even if their values are blank. If a column is missing, an error occurs when the test is run.

  All columns other than the above are regarded as character type columns. If a column name is written incorrectly, the character type with that name cannot be generated, and an error occurs when the test is run.

For the character type column names, specify the names of the character types that the class configured in ``characterGenerator`` can generate. The character types that can be specified when :java:extdoc:`BasicJapaneseCharacterGenerator <nablarch.test.core.util.generator.BasicJapaneseCharacterGenerator>` is configured are shown below.

* Half-width alphabetic characters (半角英字)
* Half-width numbers (半角数字)
* Half-width symbols (半角記号)
* Half-width kana (半角カナ)
* Full-width alphabets (全角英字)
* Full-width numbers (全角数字)
* Full-width Hiragana (全角ひらがな)
* Full-width Katakana (全角カタカナ)
* Full-width Kanji (全角漢字)
* Full-width symbols and others (全角記号その他)
* Chinese characters (中国語)
* Surrogate pairs (サロゲートペア)
* Line breaks (改行)
* External characters (外字)

In the columns that specify whether something is allowed (``allowEmpty`` and the character type columns), set the following values.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,20,50

  * - Setting
    - Value
    - Remarks
  * - Allowed
    - ``o``
    - Half-width lowercase letter o
  * - Not allowed
    - ``x``
    - Half-width lowercase letter x

In the columns that specify a message, enter the message expected when a validation error occurs. The format depends on the validation function as follows.

* For Bean Validation, enter the message as is. Parts of the message enclosed in ``{}`` are regarded as the pad characters described in :ref:`Use pad characters <message-format-spec>`. If the whole message is enclosed in ``{}``, it is regarded as a message ID and is resolved by :ref:`message`.
* For Nablarch Validation, enter the message ID.

Examples for Bean Validation are shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 50,50

  * - Example
    - Description
  * - ``Input required.``
    - Message entered as is (without pad characters)
  * - ``Please enter between {min} and {max} characters.``
    - Message entered as is (with pad characters)
  * - ``{nablarch.core.validation.ee.SystemChar.message}``
    - Message entered as a message ID

If ``messageIdWhenInvalidLength`` is omitted, the default value configured in :ref:`Entity Unit Test Settings <entity_unit_test_setting>` is used. Which default value is used is determined by the entries in the ``max`` and ``min`` columns as follows. If ``messageIdWhenEmptyInput`` is omitted, the value of ``emptyInputMessageId`` configured in the same settings is used.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 15,15,20,50

  * - ``max`` column
    - ``min`` column
    - Comparison of the two
    - Default value used
  * - Set
    - Not set
    - (N/A)
    - ``maxMessageId``
  * - Set
    - Set
    - ``max`` > ``min``
    - ``maxAndMinMessageId`` when exceeded, ``underLimitMessageId`` when insufficient
  * - Set
    - Set
    - ``max`` = ``min``
    - ``fixLengthMessageId``
  * - Not set
    - Set
    - (N/A)
    - ``minMessageId`` (Bean Validation only. ``max`` cannot be omitted in Nablarch Validation)

When the following method of the support class is invoked, tests are executed for each row of the test data from the perspectives in the table below.

.. code-block:: java

  void testValidateCharsetAndLength(Class entityClass, String sheetName, String id)

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 20,40,40

  * - Perspective
    - Input value
    - Condition under which the test is not executed
  * - Character type
    - A string consisting of the character type. Its length is ``max``; if ``max`` is omitted, ``min``; if both are omitted, 1.
    - None (executed as many times as there are character type columns)
  * - No input
    - A string of length 0
    - None
  * - Minimum string length
    - A string of length ``min``
    - None
  * - Maximum string length
    - A string of length ``max``
    - When ``max`` is omitted
  * - Insufficient string length
    - A string of length ``min`` minus 1
    - When ``min`` is 1 or less
  * - Excessive string length
    - A string of length ``max`` plus 1
    - When ``max`` is omitted

The character type test checks that no validation error occurs for character types set to ``o``, and that the ``messageIdWhenNotApplicable`` message occurs for character types set to ``x``. The no input test checks that no validation error occurs if ``allowEmpty`` is ``o``, and that the ``messageIdWhenEmptyInput`` message occurs if it is ``x``. Input values for perspectives other than character type consist of the character types set to ``o``. Therefore, if there is a row with no character type set to ``o``, an error occurs when the test is run.

.. tip::

  If ``min`` is omitted, the minimum string length is treated as 0 if ``allowEmpty`` is ``o``, and as 1 if it is ``x``. In either case, the insufficient string length test is not executed.

An example of the test method is shown below.

.. code-block:: java

  /** Single item validation of character type and string length */
  @Test
  void testCharsetAndLength() {
      String sheetName = "testCharsetAndLength";
      String id = "charsetAndLength";
      support.testValidateCharsetAndLength(TARGET_CLASS, sheetName, id);
  }

Test other single item validations
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The character type and string length test can cover most single item validations, but some, such as the format of date items and the range of numeric items, cannot be covered by it. Test such single item validations by describing pairs of an input value and an expected message for each property. As described above, this test method also cannot be used for a Form that holds another Form as a property.

Describe the test data as a ``LIST_MAP`` data block, with one row per test shot. The columns to be used are shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,45,25

  * - Column name
    - Contents
    - Applicable validation function
  * - ``propertyName``
    - The property name to be tested.
    - Both
  * - ``case``
    - A brief description of the test shot.
    - Both
  * - ``input1``
    - The input value. To specify multiple values for one property, add columns such as ``input2``, ``input3``, and so on.
    - Both
  * - ``messageId``
    - The message expected to occur when single item validation is executed with the input value. Leave it blank if no validation error is expected.
    - Both
  * - ``group``
    - Group of Bean Validation (optional). The specification method is the same as for the character type and string length test.
    - Bean Validation
  * - ``interpolateKey_``\ *n*
    - Key name of the pad characters (*n* is a sequential number starting from 1. Optional).
    - Bean Validation
  * - ``interpolateValue_``\ *n*
    - Value of the pad characters (*n* is a sequential number starting from 1. Optional).
    - Bean Validation

``propertyName``, ``input1``, and ``messageId`` are required columns. The message format is the same as for the character type and string length test. Input values can be created efficiently by using the special notation in :ref:`Write special values such as null, empty strings, and line breaks <testdata_notation-special_notation>`.

Invoke the following method of the support class.

.. code-block:: java

  void testSingleValidation(Class entityClass, String sheetName, String id)

.. code-block:: java

  /** Other single item validation */
  @Test
  void testSingleValidation() {
      String sheetName = "testSingleValidation";
      String id = "singleValidation";
      support.testSingleValidation(TARGET_CLASS, sheetName, id);
  }

Test setters and getters
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Check that the value set by the setter can be obtained as expected by the getter. The targets are all properties defined in the class to be tested. However, the property types that can be tested with this method are restricted as described later, and properties of types that fall under the restriction must be tested individually.

Describe the test data as a ``LIST_MAP`` data block, with one row per property. The columns to be used are shown below.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 20,80

  * - Column name
    - Contents
  * - ``name``
    - The property name.
  * - ``set``
    - The value passed to the setter. The setter is not called for rows where this is blank.
  * - ``get``
    - The expected value obtained from the getter. Rows where this is blank are not checked.

Invoke the following method of the support class. The method creates an instance of the class to be tested, sets the value of ``set`` with the setter, and then checks that the value obtained from the getter is equal to the value of ``get``.

.. code-block:: java

  void testSetterAndGetter(Class entityClass, String sheetName, String id)

.. code-block:: java

  /** Test of setters and getters */
  @Test
  void testSetterAndGetter() {
      String sheetName = "testSetterAndGetter";
      String id = "setterAndGetter";
      support.testSetterAndGetter(TARGET_CLASS, sheetName, id);
  }

.. important::

  Since Entities are automatically generated, setters and getters that are not used by the application may be generated. These cannot be tested by the request unit test, so be sure to test them with the entity unit test. On the other hand, a typical Form has only the setters and getters used by the application, so they can be tested by the request unit test. In this case, there is no need to test them with the entity unit test.

.. tip::

  The property types that can be tested with ``testSetterAndGetter`` are restricted to the following.

  * String and arrays of String
  * BigDecimal and arrays of BigDecimal
  * java.util.Date and arrays of java.util.Date (write them in the test data in ``yyyy-MM-dd`` format or ``yyyy-MM-dd HH:mm:ss`` format)
  * Classes that have a ``valueOf(String)`` method, and arrays of them (for example, Integer, Long, java.sql.Date, java.sql.Timestamp)

  For properties of other types, test them by explicitly calling the setter and getter in the test class. Describe the test data in a data block with a different ID, and obtain it with ``getParamMap`` (``getListParamMap`` if there are multiple properties to be tested). In the following example, the property ``users`` of type ``List<String>`` is tested individually.

  .. code-block:: java

    /** Test of setters and getters */
    @Test
    void testSetterAndGetter() {
        String sheetName = "testSetterAndGetter";

        // Properties that can be tested in common
        support.testSetterAndGetter(TARGET_CLASS, sheetName, "setterAndGetter");

        // Properties that cannot be tested in common
        Map<String, String[]> data = support.getParamMap(sheetName, "setterAndGetterOther");
        UserRegistrationForm form = new UserRegistrationForm();
        form.setUsers(Arrays.asList(data.get("set")));
        assertEquals(Arrays.asList(data.get("get")), form.getUsers());
    }

.. tip::

  If logic is written in a setter or getter (for example, when the setter receives a postal code divided into the first 3 digits and the last 4 digits, but the getter returns all 7 digits together), also create test shots that check that logic.

Test correlation validation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The test shown here is for when :ref:`bean_validation` is used. Create separate tests for validations that cannot be tested by the single item validation tests, such as correlation validation specified with :java:extdoc:`@AssertTrue <jakarta.validation.constraints.AssertTrue>`.

In the test data, describe the test shot list (``testShots``) and the input parameters (``params``). The required columns and the correspondence between the two follow :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`. For an example, see the entity validation example in :ref:`Write the test shot list (testShots) <testdata_examples-test_shots>`. In the correlation validation test, the following columns can be used in addition to the required columns.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 35,65

  * - Column name
    - Contents
  * - ``description``
    - A brief description of the test shot.
  * - ``group``
    - Group of Bean Validation (optional). The specification method is the same as for the character type and string length test.
  * - ``interpolateKey``\ *n*\ ``_``\ *k*
    - Key name of the pad characters (*n* corresponds to *n* of ``expectedMessageId``\ *n*, and *k* is a sequential number starting from 1. Optional).
  * - ``interpolateValue``\ *n*\ ``_``\ *k*
    - Value of the pad characters (*n* and *k* have the same meaning as above. Optional).

In the test shot list, enter only the names of the properties where a validation error occurs and the validation error messages for those properties. Do not enter properties where no validation error occurs. In the input parameters, enter the values of the properties to be verified by correlation validation, as well as the values of the required properties. Input values can be created efficiently by using the special notation in :ref:`Write special values such as null, empty strings, and line breaks <testdata_notation-special_notation>`.

.. tip::

  The properties of another Form held as a property can be specified as follows.

  .. code-block:: java

    public class SampleForm {
        /** System user */
        private SystemUserEntity systemUser;
        /** Array of phone numbers */
        private UserTelEntity[] userTelArray;
    }

  To specify a property of the held Form (``userId`` of ``SystemUserEntity``), write as follows.

  .. code-block:: text

    sampleForm.systemUser.userId

  To specify a property of an element of a Form array (the first element of the ``UserTelEntity`` array), write as follows.

  .. code-block:: text

    sampleForm.userTelArray[0].telNoArea

Invoke the following method of the support class. Since the ID of the test shot list is fixed to ``testShots``, the ID is not specified as an argument.

.. code-block:: java

  void testBeanValidation(Class entityClass, String sheetName)

.. code-block:: java

  /** Test of correlation validation */
  @Test
  void testWholeFormValidation() {
      String sheetName = "testWholeFormValidation";
      support.testBeanValidation(TARGET_CLASS, sheetName);
  }

Test validation methods
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The test shown here is for when :ref:`nablarch_validation` is used. The single item validation tests check whether the annotations added to the setters are correct, but do not execute the validation methods implemented in the Entity (static methods annotated with ``@ValidateFor``). If you implement your own validation method, create a separate test.

In the test data, describe the test shot list (``testShots``) and the input parameters (``params``). The required columns and the correspondence between the two follow :ref:`Write the test shot list (testShots) <testdata_notation-test_shots>`, and a ``description`` column that contains a brief description of the test shot can be added. For an example, see the entity validation example in :ref:`Write the test shot list (testShots) <testdata_examples-test_shots>`. Input values can be created efficiently by using the special notation in :ref:`Write special values such as null, empty strings, and line breaks <testdata_notation-special_notation>`.

Create test shots from the following two perspectives.

1. Check that the properties to be validated are specified correctly. For every property, prepare an input value that causes a single item validation error, and enter as expected values the property names of the properties to be validated and the message IDs for single item validation errors of those properties. If the specification is correct, only the properties to be validated cause validation errors.
2. Check behaviors other than the specification of the validation targets, such as correlation validation.

.. tip::

  If a property to be validated is mistakenly left out of the validation targets, the expected message is not output, so the message ID check fails. Conversely, if a property that should not be validated is mistakenly included in the validation targets, single item validation fails because the input value is invalid, and an unexpected message is output. In this way, mistakes in the validation targets can be detected.

Invoke the following method of the support class. Pass the value specified in ``@ValidateFor`` to ``validateFor``.

.. code-block:: java

  void testValidateAndConvert(Class entityClass, String sheetName, String validateFor)

.. code-block:: java

  /** Entity class to be tested */
  static final Class<SystemAccountEntity> ENTITY_CLASS = SystemAccountEntity.class;

  /** Test of the validation method */
  @Test
  void testValidateForRegisterUser() {
      String sheetName = "testValidateForRegisterUser";
      String validateFor = "registerUser";
      support.testValidateAndConvert(ENTITY_CLASS, sheetName, validateFor);
  }

Test the constructor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The test shown here is for when :ref:`nablarch_validation` is used. An Entity that checks input values with Nablarch Validation implements a constructor that takes ``Map<String, Object>`` as an argument, as described in :ref:`nablarch_validation-execute`. Check that the values specified for this constructor are correctly set to the properties. The targets are all properties defined in the class to be tested.

The test data is described in the same way as the setter and getter test described above. Describe it as a ``LIST_MAP`` data block with the ``name``, ``set``, and ``get`` columns. The value entered in ``set`` becomes the argument of the constructor, and the value entered in ``get`` becomes the expected value obtained from the getter. The restrictions on the property types that can be tested are also the same as for the setter and getter test.

Invoke the following method of the support class.

.. code-block:: java

  void testConstructorAndGetter(Class entityClass, String sheetName, String id)

.. code-block:: java

  /** Test of the constructor */
  @Test
  void testConstructor() {
      String sheetName = "testAccessor";
      String id = "testConstructor";
      support.testConstructorAndGetter(ENTITY_CLASS, sheetName, id);
  }

.. important::

  For the same reason described in the setter and getter test, be sure to test constructors with the entity unit test for Entities. There is no need to test them for typical Forms.

Create test data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Follow :ref:`How to Write Test Data <testdata_notation>` for the location and notation of test data. For examples, see :ref:`Write test data for character types and string lengths <testdata_examples-charset_and_length>`, :ref:`Write test data for setters and getters <testdata_examples-setter_and_getter>`, and the entity validation example (:ref:`Write the test shot list (testShots) <testdata_examples-test_shots>`).

Use one data section for each target to be checked.

Static master data stored in the database, such as message data and code master, is assumed to have been inserted in advance with data managed by the project. Do not create it individually as test data.

Run the test
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Run it in the same way as a normal JUnit test.

Check the test results
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The results of validation and the return values of getters are checked inside the invoked support class method. There is no need to write checking code in the test method. However, when individually testing properties that do not fall within the type restrictions in the setter and getter test, check them with JUnit's ``assertEquals`` or similar.

If a test fails, the following information is output as a message so that you can identify which test shot failed.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,60

  * - Target to be checked
    - Information output
  * - Single item validation of character type and string length
    - The perspective of the test (maximum string length, excessive string length, no input, character type, etc.), the target property name, the expected message, the message that actually occurred, and the input value and its string length
  * - Other single item validation
    - The target property name, the expected message, the message that actually occurred, and the input value and its string length (the perspective is not output)
  * - Correlation validation, validation method
    - The contents entered in the ``title`` column
  * - Setters and getters, constructor
    - The property name entered in the ``name`` column

.. tip::

  In the correlation validation and validation method tests, only the contents of the ``title`` column are output on failure. Enter contents in ``title`` that identify the test shot. In the other single item validation test, the contents of the ``case`` column are not output, so identify the failed test shot from the property name and the input value.
