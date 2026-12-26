# 1. The screens

The window keeps the layout of the web IDE, so nobody learns it twice. Each part has one job:

| Place      | What is there                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------- |
| Top bar    | Menus, project, branch, search everything, what to run, Debug, **Run**                              |
| Left bar   | Files, Search, Git, Debug, Tests, Libraries, To do, History. Account and Settings are at the bottom |
| Side panel | The panel chosen in the left bar. A second click closes it                                          |
| Middle     | Tabs, side by side if you want, with the minimap                                                    |
| Bottom     | Terminal, Problems, Build, Output, Tests                                                            |
| Status bar | Errors, compiler, position, language standard                                                       |

Every panel can move to another side, into its own window or away. **View > Reset layout** brings it all back.

## Editor

Menus are liquid glass: they bend and soften what is behind them. This is drawn by the graphics card, with our own addition to the toolkit.

![Editor with the File menu open](../pictures/editor.webp)

The same screen in the light theme:

![Editor in the light theme](../pictures/editor-light.webp)

## Start

Shown when nothing is open. Your recent projects are one click away, and the two tutorials keep their blue icons.

![Start page](../pictures/start.webp)

## New project

Pick what you want to make. The app writes an ordinary CMake project, with tests and Git if you like.

![New project window](../pictures/new-project.webp)

## Debugger

The values show beside the code. The controls float in glass over the editor and can be moved.

![Debugger stopped at a breakpoint](../pictures/debugger.webp)

## Libraries

One button per library. It fetches a ready-made build, changes the project and adds the include.

![Libraries](../pictures/libraries.webp)

## Notebook in a project

A notebook can include the project's own headers and use its libraries.

![A C++ notebook that uses the code of the project](../pictures/notebook.webp)

## Git and GitHub

Sign in once, pick a repository from a list, never handle an address. Changes, commit and history are on one screen.

![Git panel with changes and history](../pictures/git.webp)

## Settings

Groups on the left, search on top. Everything can also be edited as a text file and shared between computers. All the fun is in one place, with one switch to turn it off.

![Settings, the Look page](../pictures/settings.webp)

## When Windows blocks a program

See [chapter 4](4-windows-blocking.md) for what is behind it.

![The window that explains the block and offers two ways on](../pictures/blocked.webp)

## Still to draw

Tests panel, search results, performance view, a merge conflict, printing, the first-use setup, and narrow windows.
