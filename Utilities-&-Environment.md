## git

A version control system (VCS) is essential for any non-trivial development (I'd claim writing in general, too, but the definitions of trivial might differ). And in VCS there is not much freely available other than git anymore for good reasons. Git is powerful enough to have the development of the Linux Kernel based on it (which is where/ what for it was developed), and Microsoft Windows, too (though it is not clear how much they might have modified it for Microsoft needs), and at the same time easy enough to be used for almost all open source projects, including many done by people with very few technical skills. Git is also used extensively for many kinds of (not just technical) writing. Recently it has become common place to have the results of genAI, like the math proofs, be documented fully in git, [LaTeX](https://en.wikipedia.org/wiki/LaTeX) sources, reasoning protocols, and [Lean](https://en.wikipedia.org/wiki/Lean_(proof_assistant)) proofs all together. Git is just the standard for VCS for anything not large binary files (there isn't any good solution for that, but the git hosters, like GitHub have solutions that deal with that as well as can be, too).

- [Git User Manual](https://git-scm.com/docs/user-manual)


### Configuration

You can configure and customize git extensively. Some configuration is basically essential, some is up to taste. You can access/edit your git configuration by
```powershell
git config --global --edit
```
which will open your configured editor (should be notepad++).

My current configuration is
```txt
[user]
	name = Erik Itter
	email = <my email address, no real reason to hide it here as it is public in the public repos with the commits anyways>
	signingkey = C:\\Users\\eriki\\.ssh\\id_rsa.pub
[core]
	sshCommand = C:/Windows/System32/OpenSSH/ssh.exe
    pager = delta
[filter "lfs"]
	clean = git-lfs clean -- %f
	smudge = git-lfs smudge -- %f
	process = git-lfs filter-process
	required = true
[commit]
	gpgsign = false
[gpg]
	format = ssh
[diff]
	tool = vscode
[difftool "vscode"]
	cmd = code --wait --diff $LOCAL $REMOTE
[interactive]
    diffFilter = delta --color-only

[delta]
    navigate = true  # use n and N to move between diff sections
    dark = true      # or light = true, or omit for auto-detection
    side-by-side = true

[merge]
    conflictStyle = zdiff3

[alias]
lg1 = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(auto)%d%C(reset)' --all
lg2 = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(auto)%d%C(reset)%n''          %C(white)%s%C(reset) %C(dim white)- %an%C(reset)'
lg = lg1
[init]
	defaultBranch = main
```

My diff (`core.pager`) requires [pager](https://github.com/dandavison/delta), another Rust open source too, which can be installed via winget
```powershell
winget install dandavison.delta
```


## Powershell

- Select-String: [Searching by String Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-string?view=powershell-7.6)
```powershell
Get-ChildItem -Path C:\Windows\System32\*.txt -Recurse |
    Select-String -Pattern 'Microsoft' -CaseSensitive
```

For example trying to figure out if the weapon trait `Brutal` really works automated
```powershell
# from the daggerheart repository directory (the line break is optional.
# you probably would type it in one line if you use it alone, not part of a longer script)
Get-ChildItem -Filter *.mjs -Recurse | 
    Select-String -Pattern "Brutal" -CaseSensitive
```

For a (in the basic use) more simple alternative there is finally a real Windows version of what grep always did for UNIX and Linux. ripgrep is a Rust replacement for grep, and also available for Windows without the headache that was making GNU tools available for Windows, available through winget, too, so worth installing.
```powershell
winget install -e --id BurntSushi.ripgrep.MSVC
```


## ripgrep

For a (in the basic use) more simple alternative to Powershell's `Select-String` there is finally a real Windows version of what grep always did for UNIX and Linux. ripgrep is a Rust replacement for grep, and also available for Windows without the headache that was making GNU tools available for Windows, available through winget, too, so worth installing.
```powershell
# install ripgrep via winget in Powershell
winget install -e --id BurntSushi.ripgrep.MSVC
```

For example finding how the weapon feature `Brutal` is implemented
```powershell
rg -s 'Brutal'
```
in the root directory of the daggerheart repository displays just eight lines containing 'Brutal' in five files, where it is from the context quite obvious that 'module\dice\damageRoll.mjs' (line 303) has what I was looking for, giving me confidence that indeed it will be working as inteted. This is how one often will be able to find the relevant places in code without having to do any debugging. Of course it is even more effektive when trying to remember where one put something yourself. For more complex use cases the 1621 lines of help available by `rg --help` might help, with `rg -h` providing a short 135 lines version.