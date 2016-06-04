# DigitalRune Editor

The DigitalRune Engine contains several WPF (Windows Presentation Framework) libraries and an experimental editor.

- [DigitalRune Windows libraries for WPF](#digitalrune-windows-libraries-for-wpf)
- [DigitalRune Editor (IDE)](#digitalrune-editor-ide)
- [Screenshot](#screenshot)

## DigitalRune Windows libraries for WPF

Here is a overview of DigitalRune libraries for WPF:
* **DigitalRune.Windows** provides many useful classes for WPF
* **DigitalRune.Windows.Charts** is a WPF chart library supporting line charts, scatter plots, bar charts, pie charts, heat charts, ...
* **DigitalRune.Windows.Controls** contains custom WPF controls, including a color gradient control, color picker, command text box, drop-down button, editable text box, explorer view control, font chooser, NumericUpDown control, progress ring, property grid, split button, extended tree view, watermarked text box.
* **DigitalRune.Windows.Docking** adds support for docking window layouts.
* **DigitalRune.Windows.Framework** includes an MVVM (Model-View-ViewModel) framework, drag-and-drop support, a message bus implementation (a.k.a. mediator or event aggregator), and a screen conduction system, which simplifies the creation of complex desktop applications.
* **DigitalRune.Windows.Themes** provides several Modern UI themes (light and dark) for WPF applications.
* **ICSharpCode.AvalonEdit** is a modified version of the [AvalonEdit](http://avalonedit.net/) text editor control.

## DigitalRune Editor (IDE)

The DigitalRune Editor is an experimental IDE (integrated development environment) for 3D development. It was designed as the base for our planned game editor.

The core functionality is implemented in the libraries **DigitalRune.Editor** and **DigitalRune.Editor.Game**

**DigitalRune.Editor** implements a plug-in infrastructure. Plug-ins are called "extensions". The library includes following extensions: 
* About dialog
* Document management (to create/open/save/close documents, like text files, images, etc.)
* Error list
* Customizable window layouts
* Document outline
* Output window
* Printing service
* Property grid
* Quick launch control to execute commands
* Search service (to find and replace date in documents)
* Text editor with syntax highlighting, outlining, code snippets and IntelliSense support.
* Dark and light Modern UI themes

**DigitalRune.Editor.Game** includes extensions for 3D development:
* Color picker
* 3D model viewer for unprocessed models (e.g. FBX) and processed content (XNB files). Model problems are displayed in the Output window.
* Shader editor with syntax hightlighting and IntelliSense. Shaders can be compiled with XNA, MonoGame or FXC.
* Texture viewer

To run the editor, start the **Tests/EditorApp** project.

**Disclaimer:** Please note that this is early work in progress. There are several open issues.

## Screenshot

![DigitalRune Editor](http://i.imgur.com/gwwHCOL.png)