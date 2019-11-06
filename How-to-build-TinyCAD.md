# How to Build TinyCAD

There are a number of steps required to build TinyCAD.  Before attempting to build, please read [[Tools required to build]].

## Prepare the Source

### Change the version string

From within Visual Studio 2015, edit the version string information in the following files: 

### TinyCAD.nsi & TinyCAD_Debug.nsi. 

These are the NSIS installer scripts.  Be careful that you only change the revision string, “2.90.00” (at the time of this writing).  Change it to whatever you want it to be.  This affects only the string that the installer displays when you install TinyCAD, not anything that the TinyCAD executable itself may report.  It is important to keep these duplicate text strings synchronized.  

Note also that this file encodes the relative path element that references the “Release” or the “Debug” directory where your newly created executables will be found.

_Important_:  Please note that the NSIS installer requires that its input file, the .nsi file, contain ONLY Unix style line endings.  If you are editing this file with notepad or Word, this requirement will not be met.  I have been successful editing it with Notepad++ and either converting to Unix style line endings or telling Notepad++ that this is a Unix style line endings file and letting it simply maintain this style.  If you have any embedded DOS/Windows style line endings (i.e., CR/LF rather than just LF), you will get a compile error when attempting to build the NSIS installer.

### TinyCAD.rc

It is preferable (and safest) to modify the contents of this file from within the Visual Studio resource editor.  

Review any copyright notices in the Dialog\IDD_ABOUTBOX and update if needed.

Do not change the TinyCAD sign-on string that says “TinyCAD Version x.xx.xx Placeholder”.  This is automatically filled in at run time from the information found in the Version\VS_VERSION_INFO resource (discussed below).

Review the list of development team members in the Dialog\IDD_ABOUTBOX and update if needed.

Review the list of credits and version numbers for the included open source modules in the Dialog\IDD_ABOUTBOX and update, if needed.

Review the Version\VS_VERSION_INFO resource and update as appropriate.  Note that the last number in the ProductVersion and FileVersion fields will be modified at run time with the build number (automatically obtained from SVN) while the first 3 fields are the major/minor/reallyMinor fields and must be manually edited.  Note that while the version string is duplicated in some of the help files and other documentation files, that this location is the primary version string and is what is shown in the Help/About box and in the signon splash screen.

### Licence.rtf (installer directory)
Review the copyright dates in licence.rtf and update (in two places – one near the top of the file and one near the bottom of the file) if needed.

### TinyCAD.chm
This is a compiled Windows Help file in HTML format.  It is compiled with the Microsoft “HTML Help Workshop” which may be downloaded for free from the Microsoft web site.  This same tool or the Visual Studio editor (or any other HTML editor) may be used for editing the HTML source files that make up the TinyCAD help system.  After rebuilding the chm file, view the results and verify that the linked paths to all of the pictures were found and that the pictures are visible.  These path strings are absolute paths and very easily broken.

Review the version string, copyright notices, credits section and update as appropriate.  This is contained in index.html.

If required, you can commit any changes that you made to your own fork version control system if you are using one.  If
you have made changes that you think will be of benefit to the community in general then don't forget to submit a Pull
Request.

1. Select the proper type of build that you want (either “Release” or “Debug” unless you have customized your project) from within Visual Studio.  All official releases are made with the “Release” setting selected, not the “Debug” setting.

2. Use the Visual Studio “Build Clean” command, and then the “Build Solution” command to build your version of TinyCAD.  
Remember that you cannot use embedded spaces anywhere in the complete pathname to your working copy of TinyCAD or you will get build errors almost immediately due to limitations of one of the ancillary build tools.  

3. Ensure that there are no errors while using the C++ compiler’s warnings level 3.  It should build with 0 warnings.  No warnings at level 4 is desired, but TinyCAD is not yet clean enough for this option.  Warning level 4 mostly affects bugs that creep in when you port the source code to a different brand of compiler or to a different CPU architecture such as from x86 to x64.  

4. Please note that TinyCAD is not 64 bit safe at this time and that TinyCAD is still optionally using Microsoft’s DAO to hold the symbol library databases and DAO does not and never will support 64 bit platforms, according to Microsoft.  Only the SQLite3 symbol libraries should be used if you attempt to build a 64-bit version.  This developer is not presently aware of any 64 bit issues other than the DAO component.

5. Using the Microsoft HTML Help Workshop tool, compile the TinyCAD.hhp file.  This will create a new TinyCAD.chm file which is the compiled help file that TinyCAD will use after it is installed.

6. Run the TinyCAD.nsi NSIS installer script file.  This will create a single output file named “Setup.exe”.  This is the file that you distribute and use to install TinyCAD.  Once this is created, you don’t need anything else to install TinyCAD on your machine.  Alternatively, you can compile the TinyCAD_Debug.nsi file to make an installer from the “debug” version of the executable.  Note that the debug version runs significantly slower than the release version and requires several MB more disk space.

7. If you want to run the Debug version from within the Visual Studio environment (i.e., you don’t want to make an installer), you will need to point TinyCAD to where to find the needed .dll files.  There is probably an easier way to do this, but I have been simply copying all of the .dll files from src\libiconv\*.dll and from src\png\*.dll to the Debug directory.  I do not use the installer when debugging/developing TinyCAD, but I suspect that you must have installed TinyCAD at least once with the installer (any version) for this to work.  Note that each time that you perform a “Clean Solution” step, the DLL files will be deleted from either the Release or Debug directories, depending on which one that you are using.  The DLL files will not be deleted if you only use the “Rebuild Solution” command (almost the same as the “Clean Solution” command followed by the “Build Solution” command.



