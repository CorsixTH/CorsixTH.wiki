<a name="top"></a>

**Update: The _Preconfigured CorsixTH Eclipse Project_ has been removed from the repository. Please make your own project instead.**  
**Warning: Eclipse support for Lua development has not seen active development in a number of years. It is no longer recommended by the CorsixTH developers**

### Page Contents
1. [Install A JRE](#install_jre)
1. [Install Eclipse](#install_eclipse)
1. [Install The Lua & C++ Plugins](#install_plugins)
1. [Import A Preconfigured CorsixTH Eclipse Project](#import_project)
1. [Setup Eclipse For Debugging CorsixTH's Lua Scripts At Runtime](#setup_lua_debugging)
1. [Modify Debugger.lua To Make It Support Lua 5.3](#modify_debugger_lua)
1. [Customizing A Perspective](#customizing_interface)
1. [Making Eclipse Use Two Space Indentations](#two_space_indentations)
1. [Eclipse Programming Tips](#tips)

[Debugger Tutorials](https://github.com/CorsixTH/CorsixTH/wiki/Debugger-Tutorials)

<a name="install_jre"></a>
### Install A Java Runtime Environment
Eclipse is a Java program so whatever operating system your using you will need to install the [Java Runtime Enviroment](http://www.oracle.com/technetwork/java/javase/downloads/java-se-jre-7-download-432155.html) to run it. 

If your using a Linux distribution such as Ubuntu you should ideally download and install the JRE from a repository using your distribution's package manager.

<a name="install_eclipse"></a>
### Install Eclipse
Eclipse can be downloaded from [here](https://www.eclipse.org/downloads/). You will see there's multiple release to choose from each coming with a different set of pre-installed plugins.

If you choose the Eclipse release for C++ developers you won't have to install the "C/C++ development" plugin later (a very quick & easy process) for working with CorsixTH's Source code.

To install Eclipse simply extract it to the directory where you want Eclipse to be installed.

<a name="install_plugins"></a>
#### Install The Lua & C++ Plugins
1. Start Eclipse.
1. When your asked to select a workspace to load I recommend you create a workspace for just storing your CorsixTH project so that your tabbed views of CorsixTH files your editing will be re-opened whenever you switch back to this CorsixTH workspace:
![Workspace launcher screenshot](https://www.mediafire.com/convkey/d941/cf2de02g6ccjeh36g.jpg)
1. In Eclipse's "Help" drop down menu click on "Install New Software".
1. In the "Install New Software" window use the "Work With" drop down box to select the plugins repository for your Eclipse version and then open the "Programming Tools" category.
1. In this plugin category tick these two plugins:
 * Lua Developments Tools
 * C/C++ Development Tools
1. Now install these plugins by clicking on the "Next" button and then doing their install steps.
1. When Eclipse has been restarted click on the "Open Perspective" toolbar button and then open the Lua perspective:
!["Open Perspective button" screenshot](https://camo.githubusercontent.com/088bee50bae954e43e2370f2111f6cc862395467/68747470733a2f2f7777772e6d65646961666972652e636f6d2f636f6e766b65792f643334342f7233336c70386f3169326d3874773236672e6a7067)
1. Finally do this for the C++ perspective as well.

[▴Back to contents](#top)

<a name="import_project"></a>
#### Import A Preconfigured CorsixTH Eclipse Project
1. In Eclipse's "File" drop down menu click on: "Import"
1. In the Important window's General category click on "Existing Projects Into Workspace"
1. Click on the "Browse" button for the root directory's path and then choose: .../Github/CorsixTH/Eclipse/Luna/CorsixTH
1. After this path has been set click on the "Finish" button:
![.../Github/CorsixTH/Eclipse/Luna/CorsixTH](https://www.mediafire.com/convkey/0638/q4cd1286dqcgqji6g.jpg)

[▴Back to contents](#top)

<a name="setup_lua_debugging"></a>
#### Setup Eclipse For Debugging CorsixTH's Lua Scripts At Runtime
1. In Eclipse's "Run" drop down menu click on: "Debug Configurations"
1. Now double click on "Lua attach to application".
1. Name this debug configuration.
1. Set the "Timeout(s)" time to 600 seconds.
1. Click on the Apply button.
1. [Download debugger.lua](https://drive.google.com/open?id=0B4Dqo44FM648YVFUTkpzUlhvWE0) and then put it into your CorsixTH/Lua folder. The version downloaded with the link in Eclipse Mars doesn't work so the version I've provided a link to here is the Luna version which does work. **I reported this problem and its now been fixed in the LDT plugin's [master branch](https://hudson.eclipse.org/ldt/job/ldt-master/).**
 
 ![Debug Configurations Window Screenshot](https://www.mediafire.com/convkey/1ef7/axnjx17415294cv6g.jpg)

[▴Back to contents](#top)

<a name="modify_debugger_lua"></a>
#### Modify Debugger.lua To Make It Support Lua 5.3
**NOTE: Breakpoint use conditions don't work with Lua 5.3 but hit count use conditions do work.**
```
--FIXME: remove this hack as soon as luasocket officially support 5.2
if _VERSION == "Lua 5.2" then
  table.getn = function(t) return t and #t end
end
```
1. Remove the above statements at line 167.
2. Use the text finding tool in the program your editing this script with (CTRL + F) to find all the Lua 5.2 compatibility IF statements and make them support Lua 5.3 by adding this condition: <br>
`or _VERSION == "Lua 5.3`

[▴Back to contents](#top)

<a name="customizing_interface"></a>
### Customizing A Perspective
Eclipse allows it users to fully customize a perspective's interface by moving, opening and closing views.

So in the Lua perspective you may prefer your "Outline" view and "Script Explorer" view to not split their interface panel between them. To change this simply drag the tab for the "Outline" view next to the tab for the "Script Explorer" view.

I find the "Bookmarks" view helpful: to add this view to a interface panel click on:![Screenshot showing what to click on for adding the Bookmarks view](https://www.mediafire.com/convkey/5661/55uiaq9u3yxy95z6g.jpg) . 

To bookmark a statement right click on the grey space left of it and then click on "Add Bookmark". To jump your script editing view to a bookmarked statement double click on its name in the Bookmark view.

[▴Back to contents](#top)

<a name="two_space_indentations"></a>
### Making Eclipse Use Two Space Indentations
With the CorsixTH coding standard being two space indentations for Lua code and four space indentations for its source code changing this setting is useful because it will allow you to insert two spaces in a single key press for a single line or multiple selected lines using your tab/indentation key and by holding shift you will be able to remove two space indentations for one or more lines.

1. In the "Window" drop down menu click on "Preferences".
1. Then open the settings for: General > Editors > Text Editors:

 ![Screenshot of "Preferences" window with the text editor settings"](https://www.mediafire.com/convkey/70d9/pwg07l68anv0w4f6g.jpg)

These settings can't be project specific.

[▴Back to contents](#top)

<a name="tips"></a>
### Eclipse Programming Tips
* CTRL + L: Will move your script editing view to the statement which has the line number you provide.
* CTRL + F: Will open the find & replace tool for a file your editing.
* CTRL + H: Will open Eclipse's multiple file search tool.
* CTRL + /: Comment/Uncomment selected statements.
* CTRL + Q/Mouse's back button: Last edit location.
* You can jump your script editing view to a function/variable's declaration by clicking on its name in the "Outline" view:

 ![Screenshot of the Outline view being used](https://www.mediafire.com/convkey/f9e7/4ef2pc2ngw79nw56g.jpg)

* In the "Problems" view you can go to a detected problem's statement by double clicking on it.

 You can also change the scope of what problems are listed at once:

 ![Screenshot of the "Configure Contents" option](https://www.mediafire.com/convkey/c6bf/64z2iixtd2z8sqo6g.jpg)

[▴Back to contents](#top)