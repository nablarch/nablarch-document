.. _entity_unit_test_setting:

Entity Unit Test Settings
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
Entity unit test settings register items that are matched to the conventions of the project, such as the default values of the message IDs expected in character type and string length tests and the class that generates input values for testing.

How to use
--------------------------------------------------

Register the configuration items of entity unit tests
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In tests of single item validation for character type and string length, the testing framework automatically generates input values with varying character types and string lengths, executes validation, and compares the resulting message IDs with the expected values. Of these, the default values of the message IDs expected when the string length is invalid and when there is no input, and the classes used to generate input values and execute validation, are configured with :java:extdoc:`EntityTestConfiguration <nablarch.test.core.entity.EntityTestConfiguration>`. Register it with the name ``entityTestConfiguration`` in the component configuration file for testing. Note that the message ID expected when the character type is invalid has no default value, and is specified for each row in the required column ``messageIdWhenNotApplicable`` of the character type and string length test data.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,70

  * - Setting item name
    - Description
  * - ``maxMessageId``
    - Message ID expected when the string length is exceeded, for an item for which only the maximum string length is specified
  * - ``maxAndMinMessageId``
    - Message ID expected when the string length is exceeded, for an item for which different values are specified for the maximum and minimum string lengths
  * - ``minMessageId``
    - Message ID expected when the string length is insufficient, for an item for which only the minimum string length is specified. This setting item is for using Bean Validation, in which the maximum string length can be omitted
  * - ``underLimitMessageId``
    - Message ID expected when the string length is insufficient, for an item for which different values are specified for the maximum and minimum string lengths
  * - ``fixLengthMessageId``
    - Message ID expected when the string length does not match, for an item for which the same value is specified for the maximum and minimum string lengths (fixed length). Used both when the length is exceeded and when it is insufficient
  * - ``emptyInputMessageId``
    - Message ID expected when there is no input
  * - ``characterGenerator``
    - Class that generates input values for testing. Specify an implementation class of :java:extdoc:`CharacterGenerator <nablarch.test.core.util.generator.CharacterGenerator>`. Normally, specify :java:extdoc:`BasicJapaneseCharacterGenerator <nablarch.test.core.util.generator.BasicJapaneseCharacterGenerator>`. If omitted, an exception occurs when the test is executed
  * - ``validationTestStrategy``
    - Class corresponding to the validation function to be used. When using Bean Validation, specify :java:extdoc:`BeanValidationTestStrategy <nablarch.test.core.entity.BeanValidationTestStrategy>`. If omitted, :java:extdoc:`NablarchValidationTestStrategy <nablarch.test.core.entity.NablarchValidationTestStrategy>` for Nablarch Validation is used

Each of these message IDs is used as a default value. If the expected message ID is explicitly specified in the character type and string length test data, that value takes precedence. Which of the five message IDs related to string length is used is determined by the combination of the maximum string length (``max`` column) and the minimum string length (``min`` column) specified in the test data, and by whether the string length is exceeded or insufficient.

.. important::

  When using Nablarch Validation, always specify the maximum string length in the character type and string length test data. Since omitting it causes an exception, ``minMessageId`` is never used. When using Bean Validation, the maximum string length can be omitted. In a row in which the maximum string length is omitted, if 2 or more is specified for the minimum string length and no message ID is explicitly specified in the ``messageIdWhenInvalidLength`` column of the test data, ``minMessageId`` must be specified. If it is not specified, an exception occurs.

An example of using Bean Validation is shown below. For message IDs, specify the message ID specified in the annotation enclosed in ``{`` and ``}``. This is because the testing framework converts this value with :java:extdoc:`MessageInterpolator <jakarta.validation.MessageInterpolator>` to build the expected message.

.. code-block:: xml

  <!-- Entity unit test settings -->
  <component name="entityTestConfiguration" class="nablarch.test.core.entity.EntityTestConfiguration">
    <property name="maxMessageId"        value="{nablarch.core.validation.ee.Length.max.message}"/>
    <property name="maxAndMinMessageId"  value="{nablarch.core.validation.ee.Length.min.max.message}"/>
    <property name="minMessageId"        value="{nablarch.core.validation.ee.Length.min.message}"/>
    <property name="underLimitMessageId" value="{nablarch.core.validation.ee.Length.min.max.message}"/>
    <property name="fixLengthMessageId"  value="{nablarch.core.validation.ee.Length.fixed.message}"/>
    <property name="emptyInputMessageId" value="{nablarch.core.validation.ee.Required.message}"/>
    <property name="characterGenerator">
      <component name="characterGenerator"
                 class="nablarch.test.core.util.generator.BasicJapaneseCharacterGenerator"/>
    </property>
    <property name="validationTestStrategy">
      <component class="nablarch.test.core.entity.BeanValidationTestStrategy"/>
    </property>
  </component>

An example of using Nablarch Validation is shown below.

.. code-block:: xml

  <!-- Entity unit test settings -->
  <component name="entityTestConfiguration" class="nablarch.test.core.entity.EntityTestConfiguration">
    <property name="maxMessageId"        value="MSG00011"/>
    <property name="maxAndMinMessageId"  value="MSG00011"/>
    <property name="underLimitMessageId" value="MSG00011"/>
    <property name="fixLengthMessageId"  value="MSG00023"/>
    <property name="emptyInputMessageId" value="MSG00010"/>
    <property name="characterGenerator">
      <component name="characterGenerator"
                 class="nablarch.test.core.util.generator.BasicJapaneseCharacterGenerator"/>
    </property>
  </component>

When using Nablarch Validation, match the message IDs specified here with the component configuration file on the validator side. The validator-side settings corresponding to the above example are shown below.

.. code-block:: xml

  <property name="validators">
    <list>
      <component class="nablarch.core.validation.validator.RequiredValidator">
        <property name="messageId" value="MSG00010"/>
      </component>
      <component class="nablarch.core.validation.validator.LengthValidator">
        <property name="maxMessageId" value="MSG00011"/>
        <property name="maxAndMinMessageId" value="MSG00011"/>
        <property name="fixLengthMessageId" value="MSG00023"/>
      </component>
      <!-- Omitted -->
    </list>
  </property>
