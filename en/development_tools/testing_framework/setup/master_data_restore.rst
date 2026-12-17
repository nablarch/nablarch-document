.. _master_data_restore:

Master Data Recovery Function
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
With the Master Data Recovery Function, master data changed during test execution can be automatically returned to its original state when a test method ends. Even if there are tests that change master data, subsequent tests are not affected by those changes.

Normally, master data is not rewritten when testing. However, in tests of functions such as master maintenance functions, some tests cannot be performed without changing master data. For example, in an abnormal-case test where data that should exist does not exist, records must be deleted from the master data.

If master data is changed during a test, tests in subsequent test classes may fail because the master data is in an unintended state. To prevent such unintended test failures, when master data is updated during a test, the Master Data Recovery Function restores the master data to its original state when that test method ends.

The Master Data Recovery Function has the following features.

* Tests can always be run with master data in the correct state, regardless of the test execution order.
* Since restoration is performed automatically, there is no need to prepare restoration processing or data for restoration for each test class.
* Since data is copied in bulk table by table from the backup schema, it is faster than inserting records one by one.

Flow of master data restoration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The testing framework gets the list of watched table names from the component configuration file. During test execution, it detects whether an SQL statement that changes a watched table has been issued by monitoring the SQL log.

If an SQL statement that changes a watched table has been issued, the changed table is restored after the test method ends. In the restoration, all records of the changed table are deleted, and then all records are inserted from the same table in the backup schema prepared in advance.

.. image:: images/master_data_restore/restore_flow.png
  :scale: 100

Required schemas
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The following two schemas are required to use the Master Data Recovery Function.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,70

  * - Schema
    - Description
  * - Automated test schema
    - Schema used for automated tests
  * - Backup schema
    - Schema that stores the master data used for restoration

How to use
--------------------------------------------------
The Master Data Recovery Function is enabled when all three of the following are performed: creating the backup schema, registering the watched tables, and configuring SQL log output. Suppressing the analysis of table dependencies is performed only when necessary.

.. _master_data_restore-backup_schema:

Create the backup schema
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Create the backup schema. Create the same tables as in the automated test schema in the backup schema as well, and insert the data for restoration in advance.

.. tip::

  It is not necessary to create all tables in the backup schema. Only the tables registered as watched tables need to exist (other tables may also exist without problems). However, when the backup schema is also populated with the :ref:`Master Data Input Tool <master_data_tool>`, all tables described in the master data file to be inserted are required in the backup schema. This is because the tool copies all tables described in the master data file to the backup schema.

.. _master_data_restore-watched_tables:

Register the watched tables
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Register the master data restoration class :java:extdoc:`MasterDataRestorer <nablarch.test.core.db.MasterDataRestorer>` in the component configuration file for automated tests, and list the watched tables. The main setting items are as follows.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 25,60,15

  * - Setting item name
    - Description
    - Default value
  * - ``backupSchema``
    - Backup schema name
    - Not applicable
  * - ``tablesTobeWatched``
    - Names of the tables to be watched. Specify them as a list
    - Not applicable

In addition, add the registered master data restoration class to the list of test event listeners (``testEventListeners``). This is because the end of a test method is notified only to the classes registered in this list. An example is shown below.

.. code-block:: xml

  <!-- Master data restoration class -->
  <component name="masterDataRestorer"
             class="nablarch.test.core.db.MasterDataRestorer">
    <!-- Backup schema -->
    <property name="backupSchema" value="NABLARCH_TEST_MASTER"/>
    <!-- List of watched tables -->
    <property name="tablesTobeWatched">
      <list>
        <value>MESSAGE</value>
        <value>ID_GENERATE</value>
        <value>BUSINESS_DATE</value>
        <value>PERMISSION_UNIT</value>
        <value>REQUEST</value>
        <value>PERMISSION_UNIT_REQUEST</value>
      </list>
    </property>
  </component>

  <!-- List of test event listeners -->
  <list name="testEventListeners">
    <component class="nablarch.test.RepositoryInitializer"/>
    <component-ref name="masterDataRestorer"/>
  </list>

.. important::

  If registration in ``testEventListeners`` is omitted, master data is not restored even if the master data restoration class is defined.

  :java:extdoc:`RepositoryInitializer <nablarch.test.RepositoryInitializer>`, included in the example, is a class that restores the repository when a test class ends. Since the repository is not restored unless this class is also registered in this list, register it together with the master data restoration class.

Output the SQL log
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The Master Data Recovery Function detects changes to master data by monitoring the SQL log. Therefore, log output for that purpose is required.

In ``app-log.properties``, specify ``SqlLogWatchingFormatter``, provided by the Master Data Recovery Function, as the class name of ``sqlLogFormatter``.

.. code-block:: properties

  sqlLogFormatter.className=nablarch.test.core.db.MasterDataRestorer$SqlLogWatchingFormatter

In ``log.properties``, configure the SQL log to be output at the debug level. In the following example, :java:extdoc:`NopLogWriter <nablarch.test.core.log.NopLogWriter>`, a log writer that outputs nothing, is configured so that the SQL log is not displayed on the standard output.

.. code-block:: properties

  # Logger factory implementation class
  loggerFactory.className=nablarch.core.log.basic.BasicLoggerFactory

  # Log writer names
  writerNames=stdout,nop

  # Standard output for debugging
  writer.stdout.className=nablarch.core.log.basic.StandardOutputLogWriter
  # Log writer that outputs nothing
  writer.nop.className=nablarch.test.core.log.NopLogWriter

  # Order of available logger names
  availableLoggersNamesOrder=sql,root

  # For all loggers, output DEBUG level and above to the standard output.
  loggers.root.nameRegex=.*
  loggers.root.level=DEBUG
  loggers.root.writerNames=stdout

  # For loggers obtained with the logger name "SQL", output DEBUG level and above.
  loggers.sql.nameRegex=SQL
  loggers.sql.level=DEBUG
  loggers.sql.writerNames=nop

.. important::

  Specify ``DEBUG`` for ``loggers.sql.level``. If ``INFO`` or higher is specified, the SQL log is not output, and changes to master data cannot be detected.

.. _master_data_restore-suppress_table_sort:

Suppress the analysis of table dependencies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
When restoring data to tables with foreign keys, the restoration must take parent-child relationships into account. For this reason, by default, table dependencies are analyzed using JDBC functions, and deletion is performed starting from child tables and insertion starting from parent tables.

However, in a project with a huge number of tables, test execution time may become long due to the time required to analyze dependencies. To avoid this, a behavior is also provided that does not analyze dependencies and performs deletion and insertion of tables based on the order listed in :ref:`Register the watched tables <master_data_restore-watched_tables>`. To restore master data based on the listed order, add the following setting to the environment configuration file.

.. code-block:: properties

  nablarch.suppress-table-sort=true

.. important::

  With this setting, tables are inserted in the order listed in ``tablesTobeWatched`` and deleted in the reverse order. When restoring tables with foreign keys, list them so that parent tables come before child tables.

  This setting applies to all analyses of table dependencies performed by the testing framework. Not only the restoration of master data, but also the order of inserting preparation data and of inserting with :ref:`master_data_tool` is determined based on the listed order of tables.
