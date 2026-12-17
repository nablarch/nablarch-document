.. _html_check_tool:

HTML Check Tool
==================================================

.. contents:: Table of contents
  :depth: 3
  :local:

Function overview
--------------------------------------------------
The HTML Check Tool checks the HTML dump output by the request unit test (web application) and detects syntax errors and the use of tags and attributes prohibited by the project. Since it is built into the request unit test, there are no setup steps. Errors that are difficult to notice just by looking at the screen, such as a missing end tag, can be detected at the same time as the test is run.

Every time the request unit test (web application) sends a request, this tool reads the output HTML dump and performs the following two checks.

* Syntax check. Detects syntax errors, such as a missing end tag.
* Check for prohibited tags and attributes. Detects the use of tags and attributes written in the configuration file.

If an error is detected by either check, the details are output to the message as an issue, and an exception is thrown to fail the test method.

Only responses whose status code is less than 500 and whose ``Content-Type`` subtype starts with ``htm`` (such as ``text/html``) are checked. The HTML dump is read with UTF-8 as the character encoding.

Syntax check specifications
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The syntax check checks whether the HTML conforms to HTML4.01. Using a tag that is not defined in HTML4.01 is detected as an issue. The specifications are as follows.

* For an element whose start tag is written, the end tag cannot be omitted. Omission is not allowed even for ``p``, ``li``, ``td``, ``option``, and other elements whose end tags HTML4.01 specifies as optional. ``<html>`` and ``</html>`` cannot be omitted either.
* The ``head`` element, ``body`` element, and ``tbody`` element can be omitted entirely.
* Tag names and attribute names are not case-sensitive. ``<tr>``, ``<TR>``, ``<Tr>``, and ``<tR>`` are all treated as the same tag.
* Boolean attributes can be used. The value can be omitted, as in ``<textarea disabled>``.
* Quotes around attribute values cannot be omitted. ``<input type="text">`` is allowed, but ``<input type=text>`` is detected as an issue. Single quotes can also be used.
* The document type declaration can be omitted. When it is written, only the form with ``PUBLIC`` and a public identifier is allowed, and ``<!DOCTYPE html>`` is detected as an issue. An XML declaration may be written before the document type declaration.

.. important::

  Since the syntax check checks whether the HTML conforms to HTML4.01, this tool cannot be used in projects that write screens in HTML5. This is because ``<!DOCTYPE html>`` and tags not defined in HTML4.01, such as ``nav``, are detected as issues. In this case, configure the tool not to perform the HTML check (see :ref:`html_check_tool-switch`), or replace the check content (see :ref:`html_check_tool-replace`).

.. tip::

  If ``--`` appears within an HTML comment (from ``<!--`` to ``-->``), it is detected as an issue. When JavaScript written directly in a JSP is enclosed in ``<!--`` and ``-->``, decrement operators and consecutive hyphens in strings fall under this case.

  .. code-block:: html

    <script type="text/javascript">
    <!--
    var count = 10;
    count--;
    -->
    </script>

  In this case, ``after : "--"`` is output to the message. This can be avoided by moving the JavaScript to an external file. ``--`` written without being enclosed in a comment is not detected as an issue.

Differences from HTML4.01
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Since it has become common to manipulate the DOM dynamically on the client side, this tool allows tags with an empty body. The following descriptions are not detected as issues.

.. code-block:: html

  <!-- Empty span tag -->
  <span id="foo"></span>

  <!-- select tag without options -->
  <select id="bar"></select>

Prerequisites
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
To use this tool, the request unit test (web application) must be ready to run (see :ref:`request_unit_test_setting_web`).

How to use
--------------------------------------------------
This tool is also run when the request unit test (web application) is run. There are no steps to run it. When the default settings are loaded, a configuration file that prohibits the use of tags and attributes deprecated in the `W3C HTML4.01 Recommendation <https://www.w3.org/TR/html401/>`_ is applied, so the settings do not need to be changed (see :ref:`request_unit_test_setting_web`).

.. _html_check_tool-forbidden:

Change the prohibited tags and attributes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The tags and attributes to be prohibited are written in a configuration file in CSV format. The configuration file is included in the blank project as ``src/test/resources/nablarch/test/http-request-test/html-check-config.csv``, and the default settings refer to this path. Write a tag name and an attribute name separated by a comma on one line. To specify multiple attributes for one tag, write them on multiple lines. Tag names and attribute names are not case-sensitive, and leading and trailing spaces are removed.

.. code-block:: text

  body,bgcolor
  body,link
  body,text
  table,align
  table,bgcolor
  td,bgcolor

If the attribute name is omitted, the use of the tag itself is prohibited. Even if the attribute name is omitted, the comma cannot be omitted.

.. code-block:: text

  body,

.. important::

  If the configuration file does not meet the following conditions, an exception occurs when it is read. The exception message includes the line number of the line that does not meet the conditions.

  * Every line contains exactly one comma. There must be no line without a comma or with two or more commas.
  * There are no blank lines. A blank line is also treated as a line without a comma.
  * The tag name field is not empty.

.. important::

  Do not add a BOM to the configuration file. If there is a BOM, the tag name on the first line is read as a name that includes the BOM, and only the setting on the first line is disabled without an exception.

.. important::

  If both a line that prohibits the tag itself (``font,``) and a line that prohibits an attribute (``font,size``) are written for the same tag, the prohibition of the tag itself is disabled, and only the prohibition of the attribute is enabled. When prohibiting the tag itself, do not leave lines that prohibit attributes of that tag.

.. important::

  If a tag itself is prohibited, prohibited tags and attributes under that tag are not detected. Remove the prohibited tag, and then run the test again to check the remaining issues.

Specify the location of the configuration file in ``htmlCheckerConfig`` of ``httpTestConfiguration``. Change it when placing the file in a location different from the default settings. A relative path is resolved as a path relative to the directory where the test is run. The configuration file is read when the component configuration file is loaded.

.. code-block:: xml

  <component name="httpTestConfiguration" class="nablarch.test.core.http.HttpTestConfiguration">
    <!-- Omitted -->
    <property name="htmlCheckerConfig" value="src/test/resources/project/html-check-config.csv"/>
  </component>

.. _html_check_tool-switch:

Switch whether to run the HTML check
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Whether to perform the HTML check is switched with ``checkHtml`` of ``httpTestConfiguration``. If ``true``, the check is performed. If ``false``, it is not performed. The default value is ``true``.

.. code-block:: xml

  <component name="httpTestConfiguration" class="nablarch.test.core.http.HttpTestConfiguration">
    <!-- Omitted -->
    <property name="checkHtml" value="false"/>
  </component>

.. important::

  When leaving ``checkHtml`` as ``true``, set either ``htmlChecker`` or ``htmlCheckerConfig`` (see :ref:`request_unit_test_setting_web`).

.. _html_check_tool-replace:

Replace the check content
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
To change the content of the HTML check itself, create a class that implements :java:extdoc:`HtmlChecker <nablarch.test.tool.htmlcheck.HtmlChecker>` and set it in ``htmlChecker`` of ``httpTestConfiguration``. If an issue is found, throw :java:extdoc:`InvalidHtmlException <nablarch.test.tool.htmlcheck.InvalidHtmlException>`.

The following example is a class that only checks that the HTML starts with ``<html>``.

.. code-block:: java

  public class SimpleHtmlChecker implements HtmlChecker {

      private String encoding;

      @Override
      public void checkHtml(File html) {
          String content;
          try {
              content = new String(Files.readAllBytes(html.toPath()), encoding);
          } catch (IOException e) {
              throw new RuntimeException(e);
          }
          if (!content.trim().startsWith("<html>")) {
              throw new InvalidHtmlException("html not starts with <html>");
          }
      }

      public void setEncoding(String encoding) {
          this.encoding = encoding;
      }
  }

Register the created class as a component and refer to it from ``htmlChecker``.

.. code-block:: xml

  <component name="httpTestConfiguration" class="nablarch.test.core.http.HttpTestConfiguration">
    <!-- Omitted -->
    <property name="htmlChecker" ref="htmlChecker"/>
  </component>

  <component name="htmlChecker" class="com.example.test.htmlcheck.SimpleHtmlChecker">
    <property name="encoding" value="UTF-8"/>
  </component>

.. important::

  When ``htmlCheckerConfig`` is set, :java:extdoc:`Html4HtmlChecker <nablarch.test.tool.htmlcheck.Html4HtmlChecker>` with that configuration file applied is set in ``htmlChecker``. When replacing the check content, do not write ``htmlCheckerConfig`` in the same component.

Check the detected issues
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
If an issue is found, the corresponding test method fails, and the stack trace of the exception is output to the JUnit console.

.. image:: images/html_check_tool/how-to-trace-html.png
  :scale: 70

The format of the top-level exception message is as follows. The line number and column number in the message indicate the position in the HTML dump that was checked.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,70

  * - Type of issue
    - Message format
  * - Syntax or lexical error
    - ``syntax check failed. file = [<path of the HTML dump>]``
  * - Prohibited tag
    - ``forbidden tag or attribute detected. file = [<path of the HTML dump>] : (<tag name>) at line <line number> column <column number> is forbidden.``
  * - Prohibited attribute
    - ``forbidden tag or attribute detected. file = [<path of the HTML dump>] : (<tag name>, <attribute name>) at line <line number> column <column number> is forbidden.``

For syntax and lexical errors, the location of the issue is not output in the top-level message. The location is output in the message of the cause exception (``Caused by``) in the following format.

.. list-table::
  :class: white-space-normal
  :header-rows: 1
  :widths: 30,70

  * - Type of issue
    - Message format
  * - Syntax error
    - ``Parse error at line <line number>, column <column number>.  Encountered: <detected token>``
  * - Lexical error
    - ``Lexical error at line <line number>, column <column number>.  Encountered: "<detected character>" (<character code>), after : "<string read immediately before>"``

After checking the issues, correct the JSP that is the output source of the corresponding HTML and run the test again.

.. tip::

  The syntax check is performed before the check for prohibited tags and attributes. Since processing ends when a syntax error is detected, if a syntax error and the use of prohibited tags or attributes exist at the same time, the latter is not output. Resolve the syntax errors and then check again.

  All detected issues of prohibited tags and attributes are output together in a single message.
