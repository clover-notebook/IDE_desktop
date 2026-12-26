# The book of the desktop app

What Clover Notebook for the desktop will be, in which order it gets built, and why.

> **State: plan, 26 December 2026.** Nothing here can be installed yet. The pictures are real windows drawn by the Rust toolkit we recommend, but their buttons do nothing, and their code, names, versions and numbers are examples.

## In one minute

- **A premium tool for C and C++, free for every use.** CLion is free only for non-commercial use, and VS Code needs a compiler, extensions and setup before the first program runs.
- **Install it and press Run.** The compiler, the debugger and the libraries are part of the app.
- **Libraries with one button.** raylib, SDL3, SQLite and the other big ones arrive ready-made.
- **Notebooks that use your real project.** No other C++ IDE we know of has this built in.
- **When Windows blocks your program, you are never stuck.** The app says who blocked it and can still run it.
- **Everything the web IDE does**, then what CLion and VS Code do for C and C++, one stable version at a time.

## Chapters

1. [The screens](1-screens.md): where everything goes, with pictures
2. [Features by version](2-features.md): the full list, from 0.1 to 1.0 and after
3. [Compiler and libraries](3-compiler-and-libraries.md): how they work without any setup
4. [When Windows blocks a program](4-windows-blocking.md): the causes, checked, and what we can do
5. [How it is built](5-architecture.md): the parts, the toolkit, measurements and stability
6. [Licenses](6-licenses.md): what "all MIT" can mean
7. [Choices to correct, risks and open questions](7-decisions.md)

## Rules of the app

1. **It never loses work.** Everything typed is saved as you go, and a crash costs nothing.
2. **It works right after the installation**, also offline.
3. **Projects stay ordinary.** They open in CLion, VS Code and Visual Studio too. Nothing locks you in.
4. **It asks before anything that matters**, such as running a stranger's code or changing a setting of the computer.
5. **Fun has a switch.** Glass, plants and scenes can each be turned off, or all at once.
6. **A version is released when it is stable**, not on a date.
