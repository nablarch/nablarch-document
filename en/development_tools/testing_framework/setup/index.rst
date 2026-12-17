.. _testing_framework_setup:

Setting Up and Configuring the Testing Framework
==================================================
This section describes the setup and configuration performed by architects. All readers should read the three pages :ref:`Setting Up the Testing Framework <testing_framework_introduction>`, :ref:`Using JUnit 5 <standard_usage>`, and :ref:`Test Data Settings (Format, Location, and Omitted Values) <testdata_setting>`. Projects that continue to write tests in JUnit 4 should also read :ref:`Using JUnit 4 <junit4_support>`. Read :ref:`Fixing the System Date and Time and Generated IDs <fixed_time_and_id>`, :ref:`Entity Unit Test Settings <entity_unit_test_setting>`, :ref:`Component Unit Test Settings (Non-default Transactions) <component_unit_test_setting>`, and :ref:`Master Data Recovery Function <master_data_restore>` only when you have the corresponding tests. Of the remaining pages, read those for the processing architectures you are responsible for.

.. toctree::
   :maxdepth: 1

   introduction
   standard_usage
   junit4
   testdata
   fixed_time_and_id
   entity_unit_test
   component_unit_test
   request_unit_test/web
   request_unit_test/rest
   request_unit_test/http_messaging
   request_unit_test/batch
   request_unit_test/mom
   request_unit_test/db_queue
   deal_unit_test/rest
   deal_unit_test/http_messaging
   deal_unit_test/mom
   master_data_restore
