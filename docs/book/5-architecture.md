# 5. How it is built

## The toolkit that draws the window

This is the hardest choice to change later, so we compared them and tried one.

| Toolkit                                                                                      | Good                                                                                                                                  | Bad for us                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[GPUI](https://crates.io/crates/gpui) with [GPUI Kit](https://crates.io/crates/gpui-kit)** | Made for a code editor (Zed). Very fast. Kit has an editor, docking panels, tables, right-to-left text and support for screen readers | Young. Its interface can still change. No glass effect of its own                                                                                                               |
| [Iced](https://crates.io/crates/iced)                                                        | MIT, clean                                                                                                                            | No code editor or docking of this level. Screen readers not finished                                                                                                            |
| [egui](https://crates.io/crates/eframe)                                                      | Simple, MIT or Apache                                                                                                                 | Made for tools and games, hard to make look premium                                                                                                                             |
| [Slint](https://crates.io/crates/slint)                                                      | Mature                                                                                                                                | GPL, paid, or a special license                                                                                                                                                 |
| [Floem](https://crates.io/crates/floem)                                                      | MIT, made for an editor                                                                                                               | No release since November 2024                                                                                                                                                  |
| [Tauri](https://crates.io/crates/tauri)                                                      | Would reuse most of our web IDE                                                                                                       | A web page in a window. It uses a different browser on each system, and one IDE [left it for that reason](https://dev.to/brendonovich/moving-opencode-desktop-to-electron-4hip) |

**Decided on 26 December 2026: GPUI.** To limit the risk, only one part of our code may use it directly, and we stay on one tested version until we choose to move.

### What the experiment showed

A throwaway app drew all the pictures in this book.

| Question                  | Result on Linux                                                                                                        |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Can it draw liquid glass? | **Yes**, with our own addition of one shader. Windows and macOS use other graphics systems and each need the same work |
| Time to a drawn window    | **0.13 to 0.17 s** over 80 starts, without a graphics card                                                             |
| Crashes while starting    | None in those 80                                                                                                       |
| Size                      | 36 MB, without the compiler                                                                                            |
| Memory                    | 200 MB, high because the processor also did the work of a graphics card                                                |
| Parts pulled in           | About 690 Rust packages, counting those for other uses                                                                 |

Not tried: Windows, macOS, a real graphics card, very long files, typing. A real app does more, so expect a slower start. Our goal is under one second.

The number of packages is far from "only the most needed ones". Nearly all come with the window toolkit, which handles three graphics systems, fonts and input on three systems. Writing that ourselves would take years and be less stable. Everything above it, we choose one by one.

## Our own parts

Each is separate, has its own tests, and knows nothing about windows. Only the last two draw.

| Part        | Job                                                            |
| ----------- | -------------------------------------------------------------- |
| `text`      | Text of a file, undo, cursors, very long files                 |
| `workspace` | Files, folders, watching changes, saving safely, local history |
| `project`   | CMake and other projects, templates, what to run               |
| `toolchain` | The included compiler, other compilers, building               |
| `run`       | Starting programs, terminal, the safe box, who blocked it      |
| `language`  | Talks to clangd                                                |
| `debug`     | Talks to LLDB                                                  |
| `notebook`  | Cells, sessions, charts, pictures, sound                       |
| `libraries` | Search, download, check, add, remove                           |
| `git`       | Git and GitHub                                                 |
| `settings`  | Settings, themes, shortcuts, languages                         |
| `commands`  | The list of everything the app can do                          |
| `ui`        | Our buttons, panels, glass and ASCII scenes                    |
| `app`       | Puts it together                                               |

clangd and LLDB run as separate programs and speak standard protocols (LSP and DAP). If one crashes, the app restarts it and your work isn't touched. IDEs for other languages can later share everything except the parts for C and C++.

## Extensions

They come after 1.0, but the place for them is made at the start. Every command, panel, theme, language and setting is registered in one list, ours included. An extension will add to the same list, so it can change the whole app, not only a corner of it.

Extensions will be WebAssembly, as in [Zed](https://zed.dev/docs/extensions). They can be written in several languages, work on every system, and can't touch files or the internet until the person allows it.

## Stability

- **No lost work.** A file is written beside the old one, then swapped. Unsaved text is kept every moment.
- **Tested on the three systems** at every change, also by a robot that clicks through the real app and compares pictures.
- **Broken input on purpose**: damaged files, huge files, full disk, no internet, compiler that hangs.
- **Rust without `unsafe`** in our parts, except in small, reviewed places.
- **Updates that can go back.** The last version stays until the new one has started well.
- **No tracking.** A crash report is shown first and sent only with a yes.

## Shared with the web IDE

The notebook format, the themes, translations, ASCII scenes, library examples and our C libraries are the same files. The TypeScript code itself can't be reused in Rust, but its tests can: the same notebook must give the same result in both.
