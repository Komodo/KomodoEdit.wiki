[[_TOC_]]

# <a name="debugruby_top" id="debugruby_top">Debugging Ruby</a> (Komodo IDE only)
**Tutorial**

*   [Ruby Tutorial](tutorial/rubytut#rubytut_top)

Komodo can debug Ruby programs locally or remotely. The instructions below describe how to configure Komodo and Ruby for debugging. For general information about using the Komodo debugger, see [Komodo Debugger Functions](debugger#debugger_top).

Debugger commands can be accessed from the **Debug** menu, by shortcut keys, or from the Debug Toolbar. For a summary of debugger commands, see the [Debugger Command List](debugger#How_use_Debugger).

## <a name="Configure_Ruby_Debugger" id="Configure_Ruby_Debugger">Configuring the Ruby Debugger</a>

To specify which Ruby interpreter Komodo uses for debugging:

1.  Select **Edit|Preferences** (OS X: **Komodo|Preferences**).
2.  In the Preferences dialog box under **Languages**, click **Ruby**. Komodo searches for Ruby interpreters on your system and displays them in the drop-down list.
3.  If the preferred interpreter is in this list, click to select it. If not, click **Browse** to locate it.
4.  Click **OK**.

To start a local Ruby debugging session:

On the **Debug** menu or Debug Toolbar, click **Go/Continue** or **Step In** to invoke the debugging session. See [Komodo Debugger Functions](debugger#debugger_top) for full instructions on using Komodo's debugging functionality.

**Note:** Mac OS X users may have to install a more recent version of Ruby (1.8.4 or greater). Linux users on x86_64 systems will need to install a 64 bit version of the `ruby-debug` library (see the [Komodo FAQ entry](trouble#ruby_debug_x64) for more information).

## <a name="Ruby_Remote_Debugger" id="Ruby_Remote_Debugger">Debugging Ruby Remotely</a>

When debugging a Ruby program remotely, the program is executed on the remote system and the debug output is sent to Komodo. Komodo controls the debugging session (e.g. stepping and breakpoints) once the session starts on the remote system.

1.  Install the Ruby debugger application and associated files on the remote machine. All of these files are included in _/lib/support/dbgp/rubylib_ beneath the Komodo installation directory (_/Contents/SharedSupport/dbgp/rubylib_ on ac OS X). Copy the contents of the _rubylib_ directory to a convenient location on the remote machine. **Note**:Some of these files are shared library files (.so), which are platform specific. If your Komodo installation is on a different platform, the easiest step is to download Komodo IDE for that platform, and pull the Ruby debugger out of that installation.
2.  [Start Komodo](starting#starting_top) on the local machine.
3.  On the remote machine, set the `dbgdir` variable to specify the location of the remote machine directory where you copied _rdbgp.rb_ and its associated files.

    **Windows**

```
set dbgdir=<Path_To_rbdbgp.rb>
```

    **Linux/Mac OS X**

```
dbgdir=<Path_To_rbdbgp.rb>
```

4.  On the remote machine, set the `RUBYDB_OPTS` variable his supplies the Ruby interpreter with the information that is necessary to connect to the Komodo application running on the local machine.

    **Windows**

```
set RUBYDB_OPTS=remoteport=<ServerName>:<Port>
    set RUBYOPT=
```

    **Linux/Mac OS X**

```
export RUBYDB_OPTS=remoteport=<Server_Name>:<Port>
    unset RUBYOPT
```

5.  Start the debugger and open the program that you want to debug.
6.  **Windows**

```
ruby -I%dbgdir% -r %dbgdir%\rdbgp.rb <Program_To_Debug.rb>
```

    **Linux/Mac OS X**

```
ruby -I"$dbgdir" -r "$dbgdir"/rdbgp.rb <Program_To_Debug.rb>
```

    The remote file will open in Komodo with the debugger stopped at the first line of executable code. A yellow arrow indicates the current position. You can now set breakpoints in this file, step through, and use other Komodo debugging features as if it were a local file. However, you cannot modify the file.

<table align="center" width="60%">

<tbody>

<tr>

<td class="startupBox">

**Note**: For Komodo to open an editable copy of the file, a [Mapped URI](debugger#remote_uri_mapping) must be created to link the file on the remote filesystem with the URI Komodo receives from the remote debugger.

</td>

</tr>

</tbody>

</table>

### <a name="rdbgp_stop_next" id="rdbgp_stop_next">Setting a Break in your Ruby Code</a>

To break into a remote debugging session directly from within your Ruby code, insert the following:

```
ENV['RUBYDB_OPTS'] = 'remoteport=_<Server_Name>:<Port>_'
$:.push('_<Path_To_rdbgp.rb>_')
require 'rdbgp'
```

The first two lines set up the environment for remote debugging (similar to steps three and four [above](#Ruby_Remote_Debugger)). The third line loads the debugger which breaks immediately by default.

Once the debugger has been loaded, subsequent breaks can be specified in the program with the `Debugger.current_context.stop_next` function. It's a good idea to wrap this function in a `begin ... end` block in case the module wasn't loaded:

```
begin;
        Debugger.current_context.stop_next = 1;
rescue Exception; 
end
```

These in-code breakpoints can be easily toggled by changing the boolean value (i.e. 1 = enabled, 0 = disabled).

### <a name="Ruby_Debugging_and_Rubygems" id="Ruby_Debugging_and_Rubygems">Rubygems and RUBYOPT</a>

[Rubygems](http://rubygems.org/) is the most commonly used framework for managing third-party Ruby modules.

Rubygems is included with the One-Click Installer (available at [http://rubyforge.org/projects/rubyinstaller/](http://rubyforge.org/projects/rubyinstaller/)). This installer adds the environment variable `RUBYOPT=rubygems` to the list of system variables. This is usually correct behavior, as it automatically enables all your Ruby scripts to use rubygems to find modules. However, it will cause the Ruby debugger to always step into a file called `ubygems.rb` (a simple wrapper around `rubygems.rb`) when debugging.

There are three ways to avoid this:

*   Set a breakpoint on the first line of the main file, and start the debugger with **Go** instead of the **Step Into**.
*   In Komodo's [Environment](prefs#Environment) preferences, set the `RUBYOPT` environment variable an empty string.
*   When you start the debugger, choose the **Environment** tab in the Debugging Options dialog box, add a new entry for `RUBYOPT` in the **User Environment Variables** box, and leave its value empty.

## <a name="Ruby_Rails_Debugging" id="Ruby_Rails_Debugging">Debugging Rails Applications</a>

Ruby on Rails applications can be debugged locally or remotely just like any other ruby application. However, since much of the Rails framework has to run within the debugger, the process is normally slower than with a standalone ruby program.

**Note:** If your app has a Gemfile, make sure that the Gemfile isn't loading the `ruby-debug` or `ruby-debug19` gems (these are both present but commented out by default when a new Rails app is created). If the appropriate line is active (`ruby-debug` for Ruby 1.8, `ruby-debug19` for Ruby 1.9), there will be an error message referring to an "INTERNAL ERROR" where a null value was encountered.

### <a name="Local_Rails_Debugging" id="Local_Rails_Debugging">Local Rails Debugging</a>

The complexity of the Rails environment increased by an order of magnitude with version 3\. Tools like `bundler` and `rvm` help deal with the complexity, but Komodo is currently unaware of them. If you find local Rails debugging, as described below, doesn't work, you'll need to start a remote debugging session (even on the same machine), described in the next section. In particular, if you're using `rvm`, or are using `bundle exec` to start the server, you'll need to follow the "Remote Debugging" steps.

1.  Load the pertinent _app_ or _controllers_ files in Komodo.
2.  Set breakpoints in the methods where you want to stop.
3.  Load the _script/server_ file that you would normally run from the command-line.
4.  In the Debugging Configuration dialog, set the _Directory_ field to the top-level directory containing the _apps_ folder.
5.  With the _script/server_ file active, start the debugger.

### <a name="Remote_Rails_Debugging" id="Remote_Rails_Debugging">Remote Rails Debugging</a>

1.  Follow the steps described above in [Debugging Ruby Remotely](#Ruby_Remote_Debugger) to install the ruby debugger and set the environment variables `dbgdir` and `RUBYDB_OPTS`.
2.  Start the Rails _script/server_ with the ruby debugger from the top-level directory containing the _apps_ folder:

    **Windows**

```
ruby -I%dbgdir% -r %dbgdir%\rdbgp.rb script/server webrick
```

    **Linux/Mac OS X**

```
ruby -I"$dbgdir" -r "$dbgdir"/rdbgp.rb script/server webrick
```

**Note:**If you're using Rails 3, substitute `script/rails server` for `script/server` in the above code.

The remote files will open in Komodo with the debugger stopped at the first line of executable code. A yellow arrow indicates the current position. You can now set breakpoints in this file, step through, and use other Komodo debugging features as if it were a local file. Typical use involves setting breakpoints in controller and view files, pressing Continue, and then interacting with the app via a browser. The debugger should kick in and stop at the set breakpoints.

### <a name="Troubleshooting_Ruby" id="Troubleshooting_Ruby">Troubleshooting</a>

On Linux the 1.x Ruby debugger expects to find libruby.so.1.[89] on its search path. This is installed by **rvm**, but there have been reports from other systems where this file wasn't found. A generic "Failed to load file" error message at the start of debugging usually indicates this.

Ruby 2.0 debugging is supported beginning with Komodo 8.0.2.

* * *