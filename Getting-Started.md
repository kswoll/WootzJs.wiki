For the time being, there is no plugin, installer, project template, etc.  So to create a new WootzJs project, you have to perform a few manual steps.  Automation of this is planned for the future.  

Let's start with a simple "Hello World" app, where the message is printed out to your browser's developer console.  

1. First things first, you must checkout this repo somewhere.  For the sake of this document, we will assume that you are checking out to `C:\dev\WootzJs`.  

2. Now let's open Visual Studio and create a new ordinary Console application.  (WootzJs implements console applications as you'd expect &emdash; you supply an entry point and that method will be invoked upon load.)

3. Now we need to edit the project file.  Either close the project and edit it in VS, or modify it in a separate text editor. Add the following line under the root node, surrounding the other `Import` nodes:

        <Import Project="c:\dev\WootzJs\build\WootzJs.targets" />

    This imports the WootzJs targets file, which overrides `mscorlib` and prevents `System.Core` from being imported.  This allows you to know while writing your code whether a particular BCL features is available or not.

4. The Console project template creates a `Program` class with a `Main` method.  Thus, to finish up, add the following line to the method:

