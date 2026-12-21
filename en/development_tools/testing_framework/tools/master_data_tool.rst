.. _master_data_tool:

Master Data Input Tool
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
The Master Data Input Tool inserts master data into the database. The data to be inserted is written in the same format as the test data of automated tests. It can be written in either Excel format or YAML format. By running an Ant target, the same data can be inserted into each of the schemas for the application, for automated tests, and for backup. Since the test data format can be used as is, there is no need to learn a separate notation just for master data.

To run automated tests, master data must be inserted into the database in advance. This tool reads files written in the same format as test data and inserts the master data into the database. This tool has the following features.

* Data can be written in the same format as the test data of automated tests.
* Since the component configuration file of Nablarch Application Framework is used, there is no need to prepare a separate configuration file.
* Data can also be inserted into the backup schema used by :ref:`master_data_restore` by running the same target.

Applications that use multi-threading are not supported by the testing framework itself (see :ref:`testing_framework_about`).

.. tip::

  When a project is built using :ref:`blank_project`, :ref:`gsp-dba-maven-plugin <gsp-maven-plugin>` is configured as a database-related tool. Therefore, it is recommended to use :ref:`gsp-dba-maven-plugin <gsp-maven-plugin>` instead of this tool to insert master data into the database.

.. important::

  Set ``testDataParser`` in the component configuration file to the parser that matches the format of the master data files. If the parser for YAML format is set for files in Excel format, or the parser for Excel format is set for files in YAML format, the parser cannot find the data to read, and an exception occurs. Use ``.yaml`` as the extension of master data files in YAML format. Files with the ``.yml`` extension are not read: if a file with the same name but the ``.yaml`` extension exists, that file is read instead; otherwise, the same exception occurs. For examples of ``testDataParser`` settings, see :ref:`Change the default values of omitted table columns <testdata_setting-column_default_values>` for Excel format, and :ref:`Change the test data format to YAML <testdata_setting-yaml>` for YAML format.

  Master data is read from the file named by taking the part of the file name before the first ``.`` and adding ``.xls`` (or ``.xlsx`` if no such file exists) in Excel format, or ``.yaml`` in YAML format. Therefore, in the following cases, the data is read from a file other than the file that matched the pattern.

  * When the file name contains two or more ``.`` characters (for example, ``MASTER_DATA.v2.xls`` is read from ``MASTER_DATA.xls``, and ``MASTER_DATA.v2.yaml`` is read from ``MASTER_DATA.yaml``)
  * When ``.xls`` and ``.xlsx`` files with the same name are in the same directory (the data for the ``.xlsx`` file is also read from the ``.xls`` file)

  An exception occurs when the file to be read does not exist, or, in Excel format, when the file to be read has no sheet with the same name as a sheet in the file that matched the pattern. In other cases, no exception occurs, and the data in the file to be read is inserted. Do not include two or more ``.`` characters in file names, and do not place ``.xls`` and ``.xlsx`` files with the same name in the same directory.

  If the parser can read the file (in Excel format, the sheet), no exception occurs even if no table is written in it, and it is treated as having zero records to insert.

.. _master_data_tool-setup:

Setup
--------------------------------------------------
This tool is implemented by :java:extdoc:`MasterDataSetUpper <nablarch.test.core.db.MasterDataSetUpper>` in ``nablarch-testing``. A build file and configuration files for starting it from Ant are provided as a distribution. Obtain the dependent jar files, extract the distribution, and set the backup schema name.

Prerequisites
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The following conditions must be met to use this tool.

* Ant and Maven are installed
* ``nablarch-testing`` has been added to the dependencies as described in :ref:`Setting Up the Testing Framework <testing_framework_introduction>`
* The project has the Maven standard directory structure. Projects generated from the archetypes of :ref:`blank_project` meet this condition
* All tables written in the master data files have been created in the schema for automated tests
* The same tables have also been created in the backup schema (see :ref:`Create the backup schema <master_data_restore-backup_schema>`)

Only the tables need to be created in the backup schema; this tool inserts the data for restoration. If you do not insert data into the backup schema, this condition does not apply.

Obtain the dependent jar files and extract the distribution
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Run the following commands in the same directory as pom.xml to compile the project and download the jar files to the ``lib`` directory.

.. code-block:: bash

  mvn compile
  mvn dependency:copy-dependencies -DoutputDirectory=lib

Download the following file and extract it in the same directory as pom.xml.

* :download:`master-data-setup-tool.zip <downloads/master_data_tool/master-data-setup-tool.zip>`

Since the zip file contains no directories, the following six files are placed in the same directory as pom.xml.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 40,60

  * - File name
    - Description
  * - ``master_data-build.xml``
    - Ant build file
  * - ``master_data-build.properties``
    - Property file for environment settings
  * - ``master_data-log.properties``
    - Log output configuration file
  * - ``master_data-app-log.properties``
    - Output configuration file for the application log
  * - ``MASTER_DATA.xls``
    - Master data file
  * - ``MASTER_DATA-FOR_UI_TEST.xls``
    - Master data file (data of the ``REQUEST`` table)

The two master data files contain the master data of the Nablarch sample application. If you run the tool with them as is, all data in the tables written in them is replaced. Delete unnecessary sheets and replace the data with the data to be inserted before use.

.. tip::

  Ant resolves relative paths based on the directory where the build file is located (``basedir="."`` in ``master_data-build.xml``). Since both the project root (``project.root``) and the storage location of the master data (``masterdata.dir``) are ``./``, the distribution must be placed in the same directory as pom.xml.

Set the backup schema name
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Set the backup schema name in ``masterdata.test.backup-schema`` of ``master_data-build.properties``.

.. code-block:: properties

  masterdata.test.backup-schema=NABLARCH_TEST_MASTER

If the Master Data Recovery Function is not used, leave this value empty. Data is then not inserted into the backup schema.

In projects where the name of the component configuration file is not ``unit-test.xml``, also modify ``masterdata.config``. Other settings do not need to be modified unless the directory structure is changed.

How to use
--------------------------------------------------
Complete the steps in :ref:`Setup <master_data_tool-setup>` beforehand. If the application source has been changed, run ``mvn compile`` before running the tool so that the changed classes are loaded.

Write the master data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Write the data to be inserted in the master data file as preparation data (``SETUP_TABLE``). The notation is the same as for the test data of automated tests (see :ref:`Write table data <testdata_notation-table_data>`). Data of expected-value data types (such as ``EXPECTED_TABLE``) is not inserted even if it is written.

All master data files that match the pattern specified in ``masterdata.file`` of ``master_data-build.properties`` (default value: ``MASTER_DATA*.xls``) are processed. To split the data into multiple files, give them names that match this pattern and place them in the directory specified in ``masterdata.dir`` (by default, the same directory as the build file). When using files with the extension ``.xlsx`` or files in YAML format, also change ``masterdata.file`` (``MASTER_DATA*.yaml`` for YAML format).

How data sections are counted differs depending on the format. In Excel format, all sheets contained in a file are read, so data can be organized by dividing it into sheets. In YAML format, each file is itself one data section, and there is no division equivalent to a sheet. To divide data, split it into multiple files. Unlike the test data of automated tests, no data container is created, and the files are placed directly under ``masterdata.dir``.

.. important::

  Keep the tables written in the master data files and the tables registered in ``tablesTobeWatched`` of the component configuration file as the same set (see :ref:`Register the watched tables <master_data_restore-watched_tables>`). If a table is added only to the master data files, that table is excluded from the Master Data Recovery Function, and tests run after a test that changes that table see the changed data. If a table is added only to ``tablesTobeWatched``, this tool does not copy that table to the backup schema, so the table is restored with the data on the backup schema side.

Run a target
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In the same directory as pom.xml, run ``ant`` specifying the build file and the target to run. If the target name is omitted, the default target ``マスタデータ投入`` (master data input) is run.

.. code-block:: bash

  ant -f master_data-build.xml
  ant -f master_data-build.xml "データ投入(test)"

The following three targets are available.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,70

  * - Target name
    - Description
  * - ``データ投入(main)``
    - Data input (main). Reads the component configuration file with priority given to ``src/main/resources`` and inserts the data into the schema used when running the application on the application server, such as for the subfunction unit test. If no component configuration file is placed in ``src/main/resources``, the one in ``src/test/resources`` is read. Data is not inserted into the backup schema.
  * - ``データ投入(test)``
    - Data input (test). Reads the component configuration file with priority given to ``src/test/resources`` and inserts the data into the schema for automated tests. All tables written in the master data files are also copied to the backup schema.
  * - ``マスタデータ投入``
    - Master data input. Runs the above two targets in this order. This is the default target.

.. important::

  Even if the insertion fails, the Ant execution result is ``BUILD SUCCESSFUL``. Check whether the insertion succeeded in the log output to the console.

.. tip::

  When inserting data, the data in the tables written in the master data files is deleted, and then the new data is inserted. Since the deletion is performed all at once after all master data files have been read, none of the data is lost even if the data of the same table is divided into multiple data sections. However, an error occurs if rows are duplicated and violate a unique constraint. Since the reading order of data sections is not guaranteed, do not write data that depends on the order.

  The order of deletion and insertion is determined by the analysis of table dependencies. If the analysis is suppressed, the order follows the listed order of ``tablesTobeWatched`` (see :ref:`Suppress the analysis of table dependencies <master_data_restore-suppress_table_sort>`).
