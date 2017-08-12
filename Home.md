Welcome to the Test wiki!

.Net framework consists of two main components, which are versioned separately. 

A set of assemblies. 

* The .NET Framework and assemblies share the same version number.

The common language runtime (CLR), which manages and executes your app's code. 

* The CLR is identified by its own version number. 

Each version of the .NET Framework contains the common language runtime (CLR), the base class libraries, and other managed libraries. 

To find version of .net framework installed in machine, use clrver.exe 

As the name implies, this CLR Version tool (Clrver.exe) reports all the installed versions of the common language runtime (CLR) on the computer. 

This tool is automatically installed with Visual Studio. To run this tool, we need developer command prompt or visual studio command prompt. 

The Developer Command Prompt for Visual Studio automatically sets the environment variables that enable you to easily use .NET Framework tools. The Developer Command Prompt is installed with full or community editions of Visual Studio. It is not installed with the Express versions of Visual Studio.

How to run developer command prompt or visual studio command prompt. 

 In Windows 10

    Start menu -> Search box -> type "dev" or "deve". This will bring a list of installed apps that match your search pattern. 

    Choose the Developer Command Prompt (or the command prompt you want to use).

In Windows 8.1

    On the Start screen, press CTRL + TAB to open the Apps list and then enter V. 
    This will bring a list that includes all installed Visual Studio command prompts.

    Choose the Developer Command Prompt (or the command prompt you want to use).

In Windows 8

    On the Start screen, press the Windows logo key Windows logo + Z.

    Choose the Apps view icon at the bottom of the screen and then enter V. 
    This will bring a list that includes all installed Visual Studio command prompts.

    Choose the Developer Command Prompt (or the command prompt you want to use).

In Windows 7

    Choose Start, expand All Programs, and then expand Microsoft Visual Studio.

    Depending on the version of Visual Studio you have installed, choose Visual Studio Tools folder ->  
    Visual Studio Command Prompt, or the command prompt you want to use.

Running command prompt from inside Visual Studio 

For easier access, you can add the Visual Studio Developer Command Prompt or any other command prompt to the Tools menu on Visual Studio, by adding it to the external tools list. 

	Open Visual Studio -> Select the Tools menu and choose External Tools.

	On the External Tools dialog box, choose the Add button. A new entry appears

	Enter a Title for your new menu item such as Command Prompt.

	In the Command field, specify the (path to the) file you want to launch such as 
	%comspec% or C:\Windows\System32\cmd.exe.

	In the Arguments field, specify where to find the specific command prompt you want to use such as 
	/k "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\Tools\VsDevCmd.bat" 

	(this will launch the Developer Command Prompt installed with Visual Studio 2015). 
	This value needs to be changed according to your Visual Studio version and installation location.

	Choose a value for the Initial directory field such as Project Directory.

	Choose the OK button. 

After that, the new menu item is added and you can access the command prompt from the Tools menu.