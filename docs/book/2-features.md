# 2. Features by version

Each version must be stable and useful alone before the next one starts. Where a feature comes from: **W** web IDE, **V** VS Code, **C** CLion, **N** new.

The web IDE keeps growing. This list follows it as it was on 26 December 2026, and whatever it gains is added here.

## 0.1 Write and run

The base has to be excellent, because everything stands on it.

| Feature                                                                                                                     | From  |
| --------------------------------------------------------------------------------------------------------------------------- | ----- |
| Installers for Windows, macOS and Linux                                                                                     | N     |
| Editor: very long files, many cursors, block selection, folding, bracket pairs, indentation, find and replace with patterns | W V C |
| Colors for C, C++, CMake, Make, JSON, Markdown and other common files                                                       | W V   |
| Tabs, side-by-side editors, breadcrumbs, minimap, focus view, zoom                                                          | W V C |
| Files panel: folders, many files at once, drag and drop, changes made outside the app                                       | W V   |
| The included compiler: C90 to C23, C++98 to C++26, warning levels in plain words, sanitizers                                | W C N |
| Run, stop, build, arguments, working folder, environment variables. It finds the source files a program needs               | W C   |
| A real terminal with your own shell, in tabs or its own window                                                              | V C   |
| Errors in the code, with a plain explanation of who blocked a program                                                       | W N   |
| The safe box: run a program when Windows refuses it                                                                         | N     |
| Completion, parameter hints, go to definition, find references, rename, formatting                                          | W V C |
| Search in all files, and search everything with Ctrl K                                                                      | W V C |
| The 13 themes, your own colors, 9 code fonts, ligatures, liquid glass, animation speed, plants and scenes                   | W     |
| Local history of every file, automatic saving, recovery after a crash                                                       | W C   |
| Settings with search, also as a text file. Shortcuts you can change, with VS Code and CLion sets                            | V C   |
| Start page, first-use setup, both tutorials                                                                                 | W     |
| Warning before running a stranger's code                                                                                    | W V   |

## 0.2 Projects and libraries

| Feature                                                                                  | From |
| ---------------------------------------------------------------------------------------- | ---- |
| New project: program, game, app with buttons, library, notebook, from GitHub             | C N  |
| New class, header with source file, test                                                 | C    |
| CMake projects with targets, presets, Debug and Release. Editing help inside CMake files | V C  |
| Open projects made with Make, Meson or only a list of commands                           | C    |
| Code help without any build system                                                       | C    |
| **Popular libraries with one button**, with an example and documentation for each        | N    |
| Thousands more through vcpkg, from the same search                                       | V N  |
| Your own libraries, and the ones made for Clover Notebook                                | W    |
| Open work from the web IDE                                                               | N    |
| Renaming a file updates everything that refers to it                                     | W C  |
| Use another compiler: Visual Studio, GCC, Apple's Clang, WSL                             | V C  |

## 0.3 Debugger

| Feature                                                                            | From  |
| ---------------------------------------------------------------------------------- | ----- |
| Breakpoints, also with conditions, counts, messages, on functions, on data         | V C   |
| Step, run to the cursor, restart, attach to a running program                      | V C   |
| Values beside the code, variables, watches, changing a value                       | W V C |
| Call stack, threads, stopping at crashes and exceptions                            | V C   |
| Containers such as `std::vector` and `std::map` shown clearly                      | V C   |
| Memory, registers, disassembly                                                     | V C   |
| The visualizer of the web IDE: pointers and structures as a drawing, for debugging | W     |
| Class layout: size, gaps and offsets                                               | C     |

## 0.4 Git and GitHub

| Feature                                                                         | From  |
| ------------------------------------------------------------------------------- | ----- |
| Sign in to GitHub in the browser. The key stays in the system's own safe        | W V C |
| Open or create a repository from a list, never an address                       | W     |
| Commit, part of a file, amend, undo, put aside, branches, tags                  | W V C |
| Changes in the editor, side by side, who wrote a line, history as a graph       | W V C |
| Conflicts solved with three versions in view                                    | V C   |
| Pull requests and issues: read, review, open, merge                             | V C   |
| Worktrees and submodules                                                        | V C   |
| Sync workspaces and settings between computers, through your private repository | W V   |

## 0.5 Notebooks

| Feature                                                                | From |
| ---------------------------------------------------------------------- | ---- |
| `.ccnb` and `.cppcnb`, the same files as on the web                    | W    |
| Free and Top to bottom, declarations, notes with formulas and diagrams | W    |
| Charts, pictures and sound from a program                              | W    |
| Notebooks that use the project's code and libraries                    | N    |
| Debug a cell                                                           | V    |
| Export to PDF, web page or source file                                 | W V  |

## 0.6 Tests and quality

| Feature                                                                    | From  |
| -------------------------------------------------------------------------- | ----- |
| Tests panel: GoogleTest, Catch2, doctest, Boost.Test, CTest, Unity         | W V C |
| Coverage in the editor                                                     | W V C |
| Profiler, with flame graph                                                 | W C   |
| Memory mistakes, races and undefined behavior, shown at the right line     | C     |
| Clang-Tidy checks with quick fixes                                         | V C   |
| Extract, inline, move, change a signature, create missing functions        | V C   |
| Call and type hierarchies, outline, includes of a file                     | W V C |
| To do panel, code map and visual editor, once they are finished on the web | W C   |
| Result of macros and `constexpr`, step by step                             | C     |

## 0.7 Every file and every language

| Feature                                                              | From |
| -------------------------------------------------------------------- | ---- |
| Viewers: pictures, JSON, CSV, PDF, binary, Markdown                  | W V  |
| Print and export code and Markdown, what you see is what you get     | W    |
| ZIP import and export, links that open code                          | W    |
| The interface in the 11 languages of the web IDE, also right to left | W    |
| Spelling in comments, Doxygen comments and preview                   | V C  |
| Compare any two files, bookmarks, snippets, macros of keys           | V C  |
| Tasks you define, before or after a build                            | V C  |

## 0.8 and 0.9 Make it solid

No large features. Screen readers, keyboard for everything, huge projects, slow computers, old computers, translations, security review, and what people report.

## 1.0

Everything the web IDE has, and a tool someone can use every day instead of CLion for a normal desktop project in C or C++.

## After 1.0

| Feature                                                                                                                                                                         | From |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| **Extensions that can change the whole app**, kept apart from your files unless you allow it. The app is prepared for them from 0.1 ([chapter 5](5-architecture.md#extensions)) | V C  |
| Work on another computer, in WSL or in a container                                                                                                                              | V C  |
| Microcontrollers and other hardware                                                                                                                                             | V C  |
| Working together in the same file                                                                                                                                               | V C  |
| CUDA and other special languages                                                                                                                                                | V C  |
| A command line version of build and run                                                                                                                                         | N    |

**"All of VS Code"** is honest only with extensions. VS Code itself is small, and most of what people love in it comes from its thousands of extensions, which are made for a web browser and can't run in a Rust app. We bring what C and C++ need ourselves, and our own extensions open the rest.

**AI assistants** are now a large part of VS Code and CLion. They are left out on purpose for now, since an IDE for AI agents is a separate idea. They could come as an extension.

## What the desktop gives that a browser can't

Full speed and all processor cores, real windows for games, real threads, the network, any library, a true debugger, files that are simply on your disk, no memory limit of a tab.
