[[_TOC_]]

# <a name="unit_test_top" id="unit_test_top">Unit Testing</a>

Komodo has a unit testing interface for Perl, PHP, Ruby and Python. Unit tests can be defined within project or file preferences. Test output is displayed in the **Test Results** tab in the bottom pane. Click on an error to jump to the relevant file and line number.

## <a name="unit_test_create" id="unit_test_create">Creating and Editing Test Plans</a>

To create a test plan for a specific file, click **Tools|Test Plans|Create New Test Plan...**. File-based test plans can be edited and managed in the file's [preferences](files#files_settings) (**Edit|Current File Settings**).

To create a project-specific test plan, right-click on a project and select **Create New Test Plan...**. Project-specific test plans can be edited and managed in the project preferences.

In the "Define a new Test Plan" dialog box:

1.  Give the test plan a unique name
2.  Select the language
3.  Set the directory to run the test command in (usually the base directory of a project).
4.  Specify any additional command line options (see below).
5.  Click 'OK' to save the test plan

To edit an existing test plan, select the test plan from the drop list in the **Test Results** tab and click the **Edit Current Test Plan** button.

### <a name="unit_test_langs" id="unit_test_langs">Supported Test Frameworks by Language</a>

*   **Perl**: Uses '<tt>make test</tt>'. If no Makefile is present, it first runs '<tt>perl Makefile.PL</tt>' to generate one before running '<tt>make test</tt>'. Note: On Windows, if you're testing an XS library, and nmake wants to rebuild part of it, you need to have the Visual C++ environment loaded when Komodo is launched.
*   **Python**: Uses the <tt>unittest</tt> framework. You need to specify a list of files and/or directories to test.
*   **PHP**: Uses the <tt>PHPUnit</tt> framework. Set the test plan to point to the base directory of the project. The test harness will look for a subdirectory called _tests_.
*   **Ruby**: Runs '<tt>rake</tt>'. If the default action of the Rakefile is to run tests, no command-line options are needed. If not, enter the appropriate target for rake (e.g. '<tt>rake test</tt>').

### <a id="unit_test_libs">Adding Libraries Required for Unit Testing</a>

If the test framework you are running requires additional libraries that are not in the language interpreter's default search path (e.g. PERL5LIB or PYTHONPATH), you can add them to the language settings in the [project properties](project#project_prefs) or global [preferences](prefs#lang_config).

## <a name="unit_test_run" id="unit_test_run">Running a Test Plan</a>

To run a test plan, select it from the drop list in the **Tests Results** tab in the bottom pane and click the **Run Test Plan** button. The drop list shows all test plans available for the current file and in the [active project](project).

These plans can also be started from the **Tools|Test** menu.

Project-specific test plans can be run by right-clicking on the project to bring up the context menu, then selecting the test plan from the **Test** sub-menu.

## <a name="importing_global_test_plans" id="importing_global_test_plans">Importing Global Test Plans</a>

Version 4.3 of Komodo allowed the creation of global test plans. Since these are almost always associated with specific files, version 4.4 has replaced global test plans with file-specific ones.

To copy or move a global test plan into the current document's preferences, select **Tools|Test|Move Global Test Plans to Document**. This opens the "Import Global Test Plans" dialog. Select the desired test plans and click **Move** (deletes the global test plans), or **Copy** (leaves them available for other documents).

* * *