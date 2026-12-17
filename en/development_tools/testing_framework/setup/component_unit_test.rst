.. _component_unit_test_setting:

Component Unit Test Settings (Non-default Transactions)
==================================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
In component unit tests, the default database transaction is started and ended before and after the execution of each test method. When testing a component that also uses transactions other than the default, specify those transactions in the environment configuration file.

How to use
--------------------------------------------------

.. _component_unit_test_setting-db_transaction:

Use transactions other than the default
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In component unit tests, :java:extdoc:`DbAccessTestSupport <nablarch.test.core.db.DbAccessTestSupport>` starts and ends the default database transaction before and after the execution of each test method. To also use other transactions, register :java:extdoc:`SimpleDbTransactionManager <nablarch.core.db.transaction.SimpleDbTransactionManager>` in the component configuration file for testing, and describe its component name in ``dbAccessTest.dbTransactionName`` of the environment configuration file. To specify multiple names, separate them with commas. If a component with the specified name is not registered, an exception occurs before the test method is executed. The default transaction is started regardless of whether this description exists. Only :java:extdoc:`DbAccessTestSupport <nablarch.test.core.db.DbAccessTestSupport>` reads this setting, and it does not affect request unit tests.

.. code-block:: properties

  dbAccessTest.dbTransactionName=employeeTransaction,departmentTransaction
