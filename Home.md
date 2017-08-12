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

Syntax for clrver.exe 

clrver [option]

If you call Clrver.exe with no options, it displays all installed CLR versions. 

Dotnet framework versions and dependencies: 

https://docs.microsoft.com/en-us/dotnet/framework/migration-guide/versions-and-dependencies 

Targeting and Running .NET Framework apps for version 4.5 and later

The .NET Framework 4.5 is an in-place update that replaces the .NET Framework 4 on your computer, and similarly, the .NET Framework 4.5.1 4.5.2, 4.6, 4.6.1, 4.6.2, and 4.7 are in-place updates to the .NET Framework 4.5, which means that they use the same runtime version, but the assembly versions are updated and include new types and members. After you install one of these updates, your .NET Framework 4, .NET Framework 4.5, or .NET Framework 4.6 apps should continue to run without requiring recompilation. However, the reverse is not true. We do not recommend running apps that target a later version of the .NET Framework on the an earlier version of the .NET Framework. For example, we do not recommend that you run an app the targets the .NET Framework 4.6 on the .NET Framework 4.5. The following guidelines apply:

In Visual Studio, you can choose the .NET Framework 4.5 as the target framework for a project (this sets the Microsoft.Build.Tasks.GetReferenceAssemblyPaths.TargetFrameworkMoniker property) to compile the project as a .NET Framework 4.5 assembly or executable. This assembly or executable can then be used on any computer that has the .NET Framework 4.5, 4.5.1, 4.5.2, 4.6, 4.6.1, 4.6.2, or 4.7 installed.

In Visual Studio, you can choose the .NET Framework 4.5.1 as the target framework for a project (this sets the Microsoft.Build.Tasks.GetReferenceAssemblyPaths.TargetFrameworkMoniker property) to compile the project as a .NET Framework 4.5.1 assembly or executable. This assembly or executable should be run only on computers that have the .NET Framework 4.5.1 or a later version of the .NET Framework installed. An executable that targets the .NET Framework 4.5.1 will be blocked from running on a computer that only has an earlier version of the .NET Framework, such as the .NET Framework 4.5, installed, and the user will be prompted to install the .NET Framework 4.5.1. In addition, the .NET Framework 4.5.1 assemblies should not be called from an app that targets an earlier version of the .NET Framework, such as the .NET Framework 4.5 .

The.NET Framework 4.5.1 and .NET Framework 4.5 are used here only as examples. This principle applies to any app that targets an a later version of the .NET Framework than the one installed on the system on which it is running.

Some changes in the .NET Framework may require changes to your app code; see Application Compatibility before you run your existing apps with the .NET Framework 4.5 or later versions. For more information about installing the current version, see Install the .NET Framework for developers. For information about support for the .NET Framework, see Microsoft .NET Framework Support Lifecycle Policy on the Microsoft Support website.
Targeting and running apps for older versions

The .NET Framework versions 2.0, 3.0, and 3.5 are built with the same version of the CLR (CLR 2.0). These versions represent successive layers of a single installation. Each version is built incrementally on top of the earlier versions. It is not possible to run versions 2.0, 3.0, and 3.5 side by side on a computer. When you install version 3.5, you get the 2.0 and 3.0 layers automatically, and apps that were built for versions 2.0, 3.0, and 3.5 can all run on version 3.5. However, the .NET Framework 4 ends this layering approach. Starting with the .NET Framework 4, you can use in-process side-by-side hosting to run multiple versions of the CLR in a single process. For more information, see Assemblies and Side-by-Side Execution.

In addition, if your app targets version 2.0, 3.0, or 3.5, your users may be required to enable the .NET Framework 3.5 on a Windows 8 or Windows 8.1 computer before they can run your app. For more information, see Install the .NET Framework 3.5 on Windows 10, Windows 8.1, and Windows 8.


What is DNX - by the way, DNX is obsolete 

Overview

The RC1 release of .NET Core and ASP.NET Core 1.0 introduced DNX tooling. The RC2 release of .NET Core and ASP.NET Core 1.0 moved from DNX to the .NET Core CLI.

As a slight refresher, let's recap what DNX was about. DNX was a runtime and a toolset used to build .NET Core and, more specifically, ASP.NET Core 1.0 applications. It consisted of 3 main pieces:

    DNVM - an install script for obtaining DNX
    DNX (Dotnet Execution Runtime) - the runtime that executes your code
    DNU (Dotnet Developer Utility) - tooling for managing dependencies, building and publishing your applications

With the introduction of the CLI, all of the above are now part of a single toolset. However, since DNX was available in RC1 timeframe, you might have projects that were built using it that you would want to move off to the new CLI tooling.  