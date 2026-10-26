## git

A version control system (VCS) is essential for any non-trivial development (I'd claim writing in general, too, but the definitions of trivial might differ). And in VCS there is not much freely available other than git anymore for good reasons. Git is powerful enough to have the development of the Linux Kernel based on it (which is where/ what for it was developed), and Microsoft Windows, too (though it is not clear how much they might have modified it for Microsoft needs), and at the same time easy enough to be used for almost all open source projects, including many done by people with very few technical skills. Git is also used extensively for many kinds of (not just technical) writing. Recently it has become common place to have the results of genAI, like the math proofs, be documented fully in git, [LaTeX](https://en.wikipedia.org/wiki/LaTeX) sources, reasoning protocols, and [Lean](https://en.wikipedia.org/wiki/Lean_(proof_assistant)) proofs all together. Git is just the standard for VCS for anything not large binary files (there isn't any good solution for that, but the git hosters, like GitHub have solutions that deal with that as well as can be, too).

- [Git User Manual](https://git-scm.com/docs/user-manual)


## Powershell

- Select-String: [Searching by String Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-string?view=powershell-7.6)
```powershell
Get-ChildItem -Path C:\Windows\System32\*.txt -Recurse |
    Select-String -Pattern 'Microsoft' -CaseSensitive
```

For a (in the basic use) more simple alternative there is finally a real Windows version of what grep always did for UNIX and Linux. ripgrep is a Rust replacement for grep, and also available for Windows without the headache that was making GNU tools available for Windows, available through winget, too, so worth installing.
```powershell
winget install -e --id BurntSushi.ripgrep.MSVC
```