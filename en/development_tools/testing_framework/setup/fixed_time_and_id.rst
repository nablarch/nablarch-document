.. _fixed_time_and_id:

Fixing the System Date and Time and Generated IDs
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
The system date and time and IDs numbered by sequence objects change with each execution, so expected values cannot be written for them as they are. The testing framework provides a function that sets the system date and time to a fixed value and a function that replaces sequence numbering with table numbering. Both can be used regardless of the type of test. If there are tests that write registration date and time, update date and time, or numbered IDs in the expected values of tables, configure the settings on this page.

How to use
--------------------------------------------------

Fix the system date and time
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
For items that are set to the system date and time, such as the registration date and time or the update date and time, the value changes depending on the execution date if the test is executed as it is, so automated tests cannot confirm that the set value is correct. The testing framework provides a function that returns a fixed value as the system date and time. With this function, it is possible to confirm that the set value is correct by comparing it with the expected value, even for items that are set to the system date and time.

In Nablarch Application Framework, an implementation class of the :java:extdoc:`SystemTimeProvider <nablarch.core.date.SystemTimeProvider>` interface provides the system date and time. In tests, replace the place where this implementation class is specified in the component configuration file with :java:extdoc:`FixedSystemTimeProvider <nablarch.test.FixedSystemTimeProvider>`, which returns a fixed value, and specify the date and time to be fixed in the ``fixedDate`` property. An example of fixing the system date and time to 12:34:56 on September 14, 2010 is shown below.

.. code-block:: xml

  <component name="systemTimeProvider"
      class="nablarch.test.FixedSystemTimeProvider">
    <property name="fixedDate" value="20100914123456" />
  </component>

For ``fixedDate``, specify a string that matches either the ``yyyyMMddHHmmss`` (14 digits) or ``yyyyMMddHHmmssSSS`` (17 digits) format. With this setting, the system date and time that the application under test gets through ``SystemTimeProvider`` is fixed to the specified date and time.

Replace sequence numbering with table numbering
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
For processes that number values using sequence objects, the next value to be numbered cannot be predicted in advance, so expected values cannot be set. The testing framework provides a function that replaces numbering processes using sequence objects with table numbering simply by changing the component configuration file. By replacing it with table numbering, inserting preparation data into the numbering table, and setting expected values based on the inserted values, it is possible to confirm that the numbering process is performed correctly.

Assume that the production component configuration file has the following numbering settings using sequence objects.

.. code-block:: xml

  <!-- Numbering settings using sequence objects -->
  <component name="idGenerator" class="please.change.me.common.idgenerator.OracleSequenceIdGenerator">
    <property name="idTable">
      <map>
        <entry key="1101" value="SEQ_1"/> <!-- For numbering ID1 -->
        <entry key="1102" value="SEQ_2"/> <!-- For numbering ID2 -->
        <entry key="1103" value="SEQ_3"/> <!-- For numbering ID3 -->
        <entry key="1104" value="SEQ_4"/> <!-- For numbering ID4 -->
      </map>
    </property>
  </component>

In the component configuration file for testing, overwrite these settings with table numbering settings.

.. code-block:: xml

  <!-- Replace the numbering settings of sequence objects with numbering settings using a table -->
  <component name="idGenerator" class="nablarch.common.idgenerator.FastTableIdGenerator">
    <property name="tableName" value="TEST_SBN_TBL"/>
    <property name="idColumnName" value="ID_COL"/>
    <property name="noColumnName" value="NO_COL"/>
    <property name="dbTransactionManager" ref="defaultDbTransactionManager"/>
  </component>

For the meaning of each property, see :java:extdoc:`FastTableIdGenerator <nablarch.common.idgenerator.FastTableIdGenerator>`.

For examples of the preparation data and expected values of the numbering table, see :ref:`Write table data <testdata_examples-table_data>`.
