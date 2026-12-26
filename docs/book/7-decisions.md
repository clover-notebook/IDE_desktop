# 7. Choices to correct, risks and open questions

## Choices we would correct

| The idea                                         | What we suggest                                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Everything MIT**                               | Our code MIT, everything inside permissive, never GPL. See [chapter 6](6-licenses.md)                                                        |
| **Very few dependencies**                        | True for our own parts. The window toolkit alone brings hundreds. The other way is years of work for a less stable result                    |
| **All features of VS Code and CLion**            | All of them that matter for C and C++, by version. The rest through extensions                                                               |
| **An exception so Windows stops blocking**       | It can't work against Smart App Control. Explain the cause and offer the safe box                                                            |
| **F8 to run**, as on the web                     | F5 to debug and Ctrl F5 to run, like VS Code and Visual Studio. The web only avoided F5 because it reloads the page. F8 can stay as a choice |
| **Starting the app before the web IDE is ready** | Keep the order you chose. Each feature settled on the web is one less to redesign here                                                       |

## Risks

| Risk                                                     | What we do                                                                    |
| -------------------------------------------------------- | ----------------------------------------------------------------------------- |
| The size of the project. CLion has a team and many years | Small, stable versions. Stop adding when something isn't solid                |
| GPUI changes or loses its maintainers                    | One part of ours touches it, version fixed, license lets us keep our own copy |
| Three systems, no Windows or Mac here to try             | Automatic tests on GitHub's computers, then people who try early versions     |
| Large projects make clangd slow or hungry                | Limits, a visible state, and a setting to turn parts off                      |
| Building LLVM ourselves takes hours                      | On GitHub, once for each version of the compiler                              |
| Building popular libraries for three systems             | Start with ten, add more once the machine for it runs by itself               |

## Questions for later

**Signing for Windows.** Without a signature, Windows can refuse our own app.

| Way                                                                                                                   | Cost                            | Note                                                                                       |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------ |
| [SignPath Foundation](https://signpath.org/terms)                                                                     | Free for open source            | The publisher shown is SignPath Foundation. The project has to apply once it has a release |
| [A certificate](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)               | About 150 to 300 dollars a year | Shows the owner's name                                                                     |
| [Microsoft's signing service](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options) | About 10 dollars a month        | For people only in the US and Canada, for organizations also in the EU                     |
| Microsoft Store                                                                                                       | Signed by Microsoft             | A second way to install, not the only one                                                  |

We suggest SignPath, plus the Store later. It becomes necessary with the first public version.

**Signing for macOS.** Apple asks for a [developer membership](https://flaviocopes.com/apple-developer-free-vs-paid/), 99 dollars a year. Without it, people must allow the app by hand in the system settings.

**First things to try**, before anything else is built on them:

1. A blocked program and the safe box on a real Windows 11 PC with Smart App Control on
2. Glass on Windows and macOS
3. A file of 200,000 lines, typed in
4. raylib added with one button on the three systems
5. LLDB stopping in a program made by our Windows compiler
