# 4. When Windows blocks a program

People build a program, press Run, and Windows or an antivirus refuses it. Adding an exception often doesn't help. This chapter says why, from the makers' own pages.

> Read and compared in December 2026. **Not tried yet on a real Windows PC**, since none was available. That is the first experiment of version 0.1.

## The short answer

**The most likely cause is Smart App Control.** It explains both odd things people see: it can start from one build to the next, and exceptions do nothing.

It is a part of Windows 11 that asks Microsoft whether a program is known. A program built a second ago is known to nobody and has no signature, so [it can be blocked](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003). There is [no exception for one program](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003). The exceptions of the antivirus are a different list, which it doesn't read. Developers report [exactly this](https://learn.microsoft.com/en-ca/answers/questions/5872161/smart-app-control-blocks-winforms-wpf-sample-appli) with [their own C++ programs](https://techcommunity.microsoft.com/discussions/windows-security/windows-security-smart-control-is-blocking-my-cpp-and-exe-files-and-how-to-fix-t/4561964).

## Everything that can block, and how to tell

| Who                                                                                                                               | What it does                                                | Trace it leaves                       | Does an exception help?                                                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Smart App Control**                                                                                                             | Refuses unknown programs without a signature                | Error 4551, Code Integrity event 3077 | **No**                                                                                                                                                                                      |
| **Defender Antivirus**                                                                                                            | Mistakes a small new program for malware, may delete it     | Defender events 1116 and 1117         | Yes, for a folder                                                                                                                                                                           |
| **"Unknown programs" rule** ([ASR](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference)) | Refuses rare or new programs, mostly on managed PCs         | Defender event 1121                   | Partly                                                                                                                                                                                      |
| **Controlled folder access**                                                                                                      | Stops a program or the compiler from writing in Documents   | Defender event 1123                   | Yes, for the app                                                                                                                                                                            |
| **SmartScreen**                                                                                                                   | Warns about downloaded files                                | A blue window                         | Not needed, "Run anyway"                                                                                                                                                                    |
| **Other antivirus** (Bitdefender, Avast, Norton…)                                                                                 | Watches how new programs behave, or holds them for analysis | Its own window                        | Depends. Bitdefender's behavior shield [can't exclude a folder](https://community.bitdefender.com/en/discussion/96786/is-there-really-no-way-to-exempt-a-folder-in-advanced-thread-defense) |
| **School or company rules**                                                                                                       | Only allow chosen programs                                  | Code Integrity or AppLocker events    | Only their administrator can                                                                                                                                                                |

## What the app does

1. **It finds out who did it.** It reads the error and these event logs, and names the cause instead of showing "Access denied".
2. **It always offers a way to run: the safe box.** The program is compiled to WebAssembly and runs inside Clover Notebook, which is signed. No new program file exists, so there is nothing unknown to refuse. It is the technology of our web IDE.
3. **It opens the right Windows page** and says what changes there. It never changes a protection by itself. For Defender it can add the build folder as an exception, after a clear yes and Windows' own question.
4. **It avoids looking suspicious.** Programs are built in one steady folder, with normal version information, and libraries inside the program instead of loose DLL files, which can be blocked too.
5. **Our own app and tools are signed**, so that the compiler itself isn't refused.

![The planned window](../pictures/blocked.webp)

### Turning Smart App Control off

This is the only setting that lets every native program run. For years it couldn't be turned on again without reinstalling Windows. Microsoft says that [recent updates changed this](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003), so it can be turned on again. One [update of October 2026](https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-smart-app-control-broken-by-october-windows-update/) broke that until the next one. It protects against real malware, so the app explains the trade and leaves the choice to the person.

## What we can't solve

- **We can't promise that a native program always starts** on a PC with Smart App Control. Nobody can, including CLion and Visual Studio.
- **We can't sign people's programs for them.** A signature says who is responsible. Signing anything anyone builds would sign malware too, and our certificate would be withdrawn.
- **The safe box isn't everything.** It runs terminal programs, notebooks and simple graphics, a bit slower. Programs that need Windows itself, other processes or most outside libraries must run natively.
- **We can't pass the rules of a school or company**, and we don't try.

## Ideas we rejected

| Idea                                 | Why not                                                                   |
| ------------------------------------ | ------------------------------------------------------------------------- |
| Turn protections off silently        | Dangerous, and what malware does                                          |
| Our own certificate on each PC       | Smart App Control only trusts recognized authorities                      |
| Load native code into our signed app | It looks like an attack to antivirus programs, and could be abused as one |
