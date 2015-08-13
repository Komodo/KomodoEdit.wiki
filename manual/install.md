[[_TOC_]]

# Komodo Installation Guide

*   [Windows](#Windows)
    *   [Prerequisites](#System_Req_Win)
    *   [Installing the Komodo License](#License_Installation_Windows)
    *   [Upgrading from a Previous Komodo Version](#Upgrading_Win)
    *   [Installing Komodo on Windows](#Installing_Komodo_on_Windows)
    *   [Command Line Installation Options](#Command_Line_Installation_Win)
    *   [Starting Komodo on Windows](#Starting_Komodo_on_Windows)
    *   [Uninstalling Komodo on Windows](#Uninstalling_Komodo_Win)
*   [Mac OS X](#mac_os_x)
    *   [Prerequisites](#System_Req_OSX)
    *   [Installing the Komodo License](#License_Installation_OSX)
    *   [Upgrading from a Previous Komodo Version](#Upgrading_OSX)
    *   [Installing Komodo on OS X](#Installing_Komodo_on_OSX)
    *   [Starting Komodo on OS X](#Starting_Komodo_on_OSX)
    *   [Uninstalling Komodo on OS X](#Uninstalling_Komodo_OSX)
*   [Linux](#linux)
    *   [Prerequisites](#System_Req_Lin)
    *   [Installing the Komodo License](#License_Installation_Linux)
    *   [Upgrading from a Previous Komodo Version](#Upgrading_Lin)
    *   [Installing Komodo on Linux](#Installing_Komodo_on_Linux)
    *   [Starting Komodo on Linux](#Starting_Komodo_on_Linux)
    *   [Uninstalling Komodo on Linux](#Uninstalling_Komodo_Lin)
*   [Language and Debugging Prerequisites](#Lang_Debug_Prerequisites)
*   [Source Code Control Integration Prerequisites](#SCC_Prerequisites)

## <a name="Windows" id="Windows">Windows</a>

### <a name="System_Req_Win" id="System_Req_Win">Prerequisites</a>

#### Hardware Requirements

*   1GHz (or faster) x86 or x86_64 processor
*   1 GB RAM
*   250 MB hard disk space
*   350 MB of temporary hard disk space during installation

#### Operating System Requirements

The following platforms are officially supported. Current Critical Updates, Windows Updates, and Service Packs must be installed (see [http://windowsupdate.microsoft.com](http://windowsupdate.microsoft.com)).

*   Windows 10
*   Windows 8 _(but not supported as a Metro application)_
*   Windows 7
*   Windows Server (2008 R2 or newer)

#### Software Prerequisites on Windows

Miscellaneous Prerequisites:

*   **Perl Dev Kit**: In order to build executable programs, ActiveX controls and Windows services in Perl, you must have ActiveState's [Perl Dev Kit](http://www.activestate.com/perl-dev-kit) version 3.1 or greater installed on your system.

### <a name="License_Installation_Windows" id="License_Installation_Windows">Installing the Komodo License on Windows</a>

Komodo IDE comes with a 21-day trial license. To install a permanent license:

*   Download the license installer from the [My Account](https://account.activestate.com/) page.
*   Double-click the downloaded installer.

### <a name="Upgrading_Win" id="Upgrading_Win">Upgrading from Previous Komodo Versions</a>

Newer versions of Komodo should not be installed in the same directory as older versions. For major release upgrades (e.g. x.0 to x+1.0) the installer will automatically put Komodo in a new directory.

For minor releases (e.g. x.0 to x.1) and patch-level releases (x.1.1 to x.1.2), use the auto-update system (**Help|Check for Updates**). The changes will be applied safely in the current install directory. If you need to update using an installer, completely [uninstall](#Uninstalling_Komodo_Win) the older version before installing the new one, or manually specify a different install directory during the installation process. Your Komodo preferences will be preserved as they are installed in a different directory.

### <a name="Installing_Komodo_on_Windows" id="Installing_Komodo_on_Windows">Installing Komodo on Windows</a>

Before you start:

*   If you intend to run the installation from a shared network drive, your system must have `SYSTEM` rights (or greater) to the directory from which the installation is run. Alternatively, run the installation from a local drive.

To install Komodo on Windows:

1.  Ensure you have the prerequisite hardware and software.
2.  Download the Komodo installer file.
3.  Double-click the installer file and follow the instructions.

When installation is complete, you will see an ActiveState Komodo icon on your desktop.

### <a name="Command_Line_Installation_Win" id="Command_Line_Installation_Win">Command Line Installation Options</a>

Komodo can also be installed from the command line. For example:

```
c:\> msiexec.exe /i Komodo-_<version>_.msi
```

Komodo's installer uses Windows Installer technology, which allows you to partially control the install from the command line. For example:

#### <a name="install_silent" id="install_silent">Installing the MSI in Silent Mode</a>

You can have the Komodo installer run with a reduced user interface. For example, the following will install silently and only open a dialog when the installation is complete.

```
c:\> msiexec.exe /i Komodo-_<version>_.msi /qn+
```

The following will install with no dialog at all.

```
c:\> msiexec.exe /i Komodo-_<version>_.msi /q
```

#### <a name="install_logging" id="install_logging">Turning on Logging</a>

You can generate a log of the Komodo installation with the following command:

```
c:\> msiexec.exe /i Komodo-_<version>_.msi /L*v install.log
```

#### <a name="install_dir" id="install_dir">Controlling the Install Directory</a>

Command line options can be used to configure Komodo installation properties. The following will install Komodo to "E:\myapps\Komodo", instead of the default location:

```
c:\> msiexec.exe /i Komodo-_<version>_.msi INSTALLDIR=D:\myapps\Komodo
```

#### <a name="install_features" id="install_features">Controlling Which Features Get Installed</a>

Komodo is divided into a number of distinct features. In the "Customize Setup" dialog you can select which features to install. You can also do this on the command line with the ADDLOCAL property. For example, the following command will install just the core Komodo functionality (i.e. not the PyWin32 extensions or the documentation.

```
c:\> msiexec.exe /i Komodo-_<version>_.msi ADDLOCAL=core
```

The current set of Komodo features are:

```
core             Komodo core
env              Windows environment settings
    desktop      Desktop shortcut
    quicklaunch  Quick launch shortcut
    register     Register this as the default Komodo
docs             Documentation
```

The hierarchy denotes dependencies (i.e. to install `quicklaunch` you must install the `env`.

The **register** option puts the Komodo location in the registry so 'start komodo' works, and adds bindings for .kpz and .kpf Komodo project files.

### <a name="Starting_Komodo_on_Windows" id="Starting_Komodo_on_Windows">Starting Komodo on Windows</a>

To start Komodo on Windows, use one of the following methods:

*   Double-click the desktop icon.
*   Select **Start|Programs|ActiveState Komodo|Komodo**.
*   Add the Komodo install directory to your `PATH` environment variable, then from the command line prompt, enter `komodo`.

### <a name="Uninstalling_Komodo_Win" id="Uninstalling_Komodo_Win">Uninstalling Komodo on Windows</a>

To uninstall Komodo, select **Start|Programs|ActiveState Komodo|Modify or Uninstall Komodo**.

Alternatively, use the **Add/Remove Programs** menu (accessible from the Windows Control Panel).

## <a name="mac_os_x" id="mac_os_x">Mac OS X</a>

### <a name="System_Req_OSX" id="System_Req_OSX">Prerequisites</a>

#### Hardware Requirements

*   Intel processor
*   1 GB RAM
*   250 MB hard disk space
*   350 MB of temporary hard disk space during installation

#### Operating System Requirements

*   Mac OS X 10.9 (Mavericks) or later
*   Intel processor (x86_64 only)

### <a name="License_Installation_OSX" id="License_Installation_OSX">Installing the Komodo License on OS X</a>

Komodo IDE comes with a 21-day trial license. To install a permanent license:

*   Download the license installer from the [My Account](https://account.activestate.com/) page.
*   Double-click the downloaded zip file to unpack it (this is done automatically if you are using Safari), and double-click the enclosed license installer.

### <a name="Upgrading_OSX" id="Upgrading_OSX">Upgrading from Previous Komodo Versions</a>

Newer versions of Komodo should not be installed in the same directory as older versions.

For minor releases (e.g. x.0 to x.1) and patch-level releases (x.1.1 to x.1.2), use the auto-update system (**Help|Check for Updates**). The changes will be applied safely in the current install directory. If you need to update using an installer, completely [uninstall](#Uninstalling_Komodo_OSX) the older version or rename the .app before installing the new one. Your Komodo preferences will be preserved as they are installed in a different directory.

### <a name="Installing_Komodo_on_OSX" id="Installing_Komodo_on_OSX">Installing Komodo on Mac OS X</a>

To install Komodo:

*   [Download](http://www.activestate.com/komodo) the Komodo disk image (`Komodo-_<version>_-macosx.dmg`).
*   If the browser does not automatically mount the disk image and open the mounted folder in Finder, double-click the `.dmg` file to do so.
*   Open a new Finder window. Drag the Komodo icon from the mounted folder to the **Applications** folder.
*   If desired, drag the Komodo icon into the Dock.

### <a name="Starting_Komodo_on_OSX" id="Starting_Komodo_on_OSX">Starting Komodo on OS X</a>

Click the Komodo icon in the Dock or the **Applications** folder.

### <a name="Uninstalling_Komodo_OSX" id="Uninstalling_Komodo_OSX">Uninstalling Komodo on OS X</a>

Drag the Komodo icon into the Trash.

## <a name="linux" id="linux">Linux</a>

### <a name="System_Req_Lin" id="System_Req_Lin">Prerequisites</a>

#### Hardware Requirements

*   1GHz (or faster) x86 or x86_64 processor
*   1 GB RAM
*   250 MB hard disk space
*   350 MB of temporary hard disk space during installation

#### Operating System Requirements

**Supported operating systems**:

The following platforms are officially supported.

*   Red Hat Enterprise Linux 6 or later
*   CentOS 6.0 or later
*   Fedora Core 15 or later
*   OpenSUSE 12.1 or later
*   SuSE Linux Enterprise Desktop/Server 11.3 or later
*   Ubuntu 12.04 or later

**Other operating systems**:

Komodo may also run on other Linux based systems, or older versions of the above OS. You will need to verify this yourself, as Komodo is not tested on other platforms; and platform-specific bugs may exist there.

*   Debian GNU/Linux 4.0 ("etch")
*   Mandriva
*   FreeBSD (with [Linux binary compatibility](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/linuxemu))
*   Gentoo

#### Software Prerequisites on Linux

Installation Prerequisites:

*   **GTK+ 2.18 (or higher)**
*   **Glib 2.22** (or higher) - included in most standard Linux distributions.
*   **Pango 1.14 (or higher)**
*   **X.Org 1.0 (or higher)**
*   **Libstdc++6**
*   **gdk-pixbuf (required on come platforms like Centos 6)**
*   **Gnome libraries (libgnome, libgnomeui)**

Non-ASCII Input Requirements (IME):

*   **SuSE**: scim, scim-bridge-gtk and scim-bridge-qt packages.
*   **Ubuntu**: scim, scim-gtk2-immodule, scim-qtimm, and scim-tables-additional packages (if not already installed).
*   **Fedora Core / RHEL / CentOS**: scim, scim-gtk and scim-qtimm packages.

#### <a name="Adding_to_PATH" id="Adding_to_PATH">Adding Perl or Python to the `PATH` Environment Variable</a>

To add Perl or Python to the `PATH` environment variable, do one of the following:

*   Modify your `PATH` environment variable. For example, if you use the Bash shell, add the following line to your ~/.bashrc file:

```
export PATH=<installdir>/bin:$PATH
```

    ...where <_installdir_> points to the directory where you installed ActivePerl or ActivePython.
*   Create a symbolic link to the Perl or Python executable. For example, for ActivePerl, enter:

```
ln -s <installdir>/bin/perl /usr/local/bin/perl
```

    For ActivePython, enter:

```
ln -s <installdir>/bin/python /usr/local/bin/python
```

    ...where _<installdir>_ points to the directory where you installed ActivePerl or ActivePython.

### <a name="License_Installation_Linux" id="License_Installation_Linux">Installing the Komodo License on Linux</a>

Komodo IDE comes with a 21-day trial license. To install a permanent license:

*   Download the license installer from the [My Account](https://account.activestate.com/) page.
*   Change the permissions on the downloaded file to allow execution (e.g. ``chmod +x Komodo-<version>-<license#>.bin``)
*   Run the installer (e.g. ``./Komodo_<version>_<license#>.executable``).

### <a name="Upgrading_Lin" id="Upgrading_Lin">Upgrading from Previous Komodo Versions</a>

Newer versions of Komodo should not be installed in the same directory as older versions. For major release upgrades (e.g. x.1 to x+1.0) the installer will automatically put Komodo in a new directory.

For minor releases (e.g. x.0 to x.1) and patch-level releases (x.1.1 to x.1.2), use the auto-update system (**Help|Check for Updates**). The changes will be applied safely in the current install directory. If you need to update using an installer, completely [uninstall](#Uninstalling_Komodo_Lin) the older version before installing the new one, or manually specify a different install directory during the installation process. Your Komodo preferences will be preserved as they are installed in a different directory.

### <a name="Installing_Komodo_on_Linux" id="Installing_Komodo_on_Linux">Installing Komodo on Linux</a>

This version of Komodo allows non-root installation on Linux. Note, however, that the user who executes the license file will be the user who is licensed to use the software.

To install Komodo on Linux:

1.  Download the Komodo installer (_.tar.gz_ file) into a convenient directory.
2.  Unpack the tarball:

```
tar -xvzf Komodo-<version>-<platform>.tar.gz
```

3.  Change to the new directory:

```
cd Komodo-<version>-<platform>
```

4.  Run the install script ("install.sh"):

```
./install.sh
```

5.  Answer the installer prompts:
6.  *   Specify where you want Komodo installed, or press 'Enter' to accept the default location (`/home/<username>/Komodo-<IDE|Edit>-x.y`).The `-I` option can be used to specify the install directory. For example:

```
./install.sh -I ~/opt/Komodo-IDE-7
```

        If multiple users are sharing the system and will be using the same installation, install Komodo in a location every user can access (e.g. `/opt/Komodo-x.x/` or `/usr/local/Komodo-x.x/`).

        **Note**:

        *   Each Komodo user requires their own license key.
        *   Do not install Komodo in a path that contains spaces or non-alphanumeric characters.
        *   Be sure to install Komodo into its own directory (i.e. not directly in an existing directory containing shared files and directories such as `/usr/local`).  

7.  Once the installer has finished, add Komodo to your PATH with one of the following:
    *   Add _Komodo/bin_ to your PATH directly:

```
export PATH=<installdir>/bin:$PATH
```

    *   Add a symlink to _Komodo/bin/komodo_ from another directory in your PATH:

```
ln -s <installdir>/bin/komodo /usr/local/bin/komodo
```

        **Note**: Creating symlinks in system directories such as `/usr/bin` requires root access.

After completing the installation, you can delete the temporary directory where the Komodo tarball was unpacked.

### <a name="Starting_Komodo_on_Linux" id="Starting_Komodo_on_Linux">Starting Komodo on Linux</a>

To start Komodo on Linux enter ``komodo`` at the command line or create a shortcut on your desktop or in your toolbar using the full path to the `komodo` executable.

### <a name="Uninstalling_Komodo_Lin" id="Uninstalling_Komodo_Lin">Uninstalling Komodo on Linux</a>

To uninstall Komodo on Linux:

1.  Delete the directory that Komodo created during installation.
2.  If you wish to delete your Komodo preferences, delete the `~/.komodo` directory. If you do not delete this directory, subsequent installations of Komodo will use the same preferences.

**Note**: You cannot relocate an existing Komodo installation to a new directory by simply moving it. You must uninstall Komodo from the existing location and reinstall it in the new location.

## <a name="Lang_Debug_Prerequisites" id="Lang_Debug_Prerequisites">Language and Debugging Prerequisites</a>

*   **Debugging**: If firewall software is installed on the system, it must be configured to allow Komodo to access the network during remote debugging.
*   **Debugger Proxy**: The optional [Debugger Proxy](debugger#dbgp_proxy) (`pydbgpproxy`) requires **Python** to be installed on the target machine.
*   **Node.js**: You will need node v0.4 or greater to debug Node.js programs. You can get the latest version of Node for most platforms from [nodejs.org](http://nodejs.org/). The [komodo-debug](http://search.npmjs.org/#/komodo-debug) package can be installed with [npm](http://npmjs.org/) for remote debugging.
*   **Perl**: **Perl 5.6** or greater is required to debug Perl programs. Download the latest version of [ActivePerl](http://www.ActiveState.com/activeperl) from the ActiveState website. Ensure that the directory location of the Perl interpreter (by default, `C:\perl`) is included in your system's `PATH` environment variable. On Windows, some features such as background syntax checking and remote debugging may require ActivePerl -- there are known incompatibilities with Cygwin and msys perl.
*   **Python**: **Python 2.4** or greater is required to debug Python programs. You can download the latest version of [ActivePython](http://www.ActiveState.com/activepython/) from the ActiveState website. Ensure that the directory location of the Python interpreter (by default `C:\Pythonxx` (where "xx" is the Python version)) is included in your system's `PATH` environment variable.
*   **PHP**: **PHP 4.4** or greater is required to debug PHP programs. Download PHP from [http://www.php.net/downloads.php](http://www.php.net/downloads.php). For complete instructions for configuring Komodo and PHP, see [Configuring the PHP Debugger](debugphp#debugphp_top).
*   **Tcl**: **Tcl 7.6** or greater is required to debug Tcl programs. Download the latest version of [ActiveTcl](http://www.ActiveState.com/activetcl) from the ActiveState website.
*   **Ruby**: **Ruby 1.8.4** or greater is required to debug Ruby programs. Download the latest version of Ruby from [http://rubyinstaller.rubyforge.org/wiki/wiki.pl](http://rubyinstaller.rubyforge.org/wiki/wiki.pl). Cygwin-based versions of Ruby are currently unsupported. Ruby 1.9.1 (and later) users will need to also install ruby-debug-base (e.g. `gem install ruby-debug-base19`) as a compatible version is not shipped with Komodo.

The debugging libraries for all languages are bundled with Komodo IDE, but they are also available for download from the [Komodo Bits](http://code.activestate.com/komodo/remotedebugging/) page.

## <a name="SCC_Prerequisites" id="SCC_Prerequisites">Source Code Control Integration Prerequisites</a>

*   **CVS Source Control Integration**: Requires CVS, which is available from [http://www.nongnu.org/cvs/](http://www.nongnu.org/cvs/), or the latest stable version of CVSNT, which is available from [http://www.cvsnt.org/wiki/](http://www.cvsnt.org/wiki/).
*   **CVS Source Control Integration using Putty** (Windows): Requires Putty version 0.52 or greater.
*   **Perforce Source Control Integration**: Requires a connection to a Perforce server with version 99.1 or later.
*   **Subversion Source Code Control Integration**: Requires the svn command line client, available from [http://subversion.tigris.org/](http://subversion.tigris.org/). Komodo cannot use the TortoiseSVN client as its SVN executable.