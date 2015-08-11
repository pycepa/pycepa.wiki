# This is where we list what it works on :)

***TODO: This table needs filling in once tests are ran***


## Linux Compatibility Tests
| Distribution | Version | Arch | uname -a | python -V | Working? | Date | Commit |
|--------------|---------|--------------|----------|-----------|----------|----------|----------|
| Ubuntu | 15.04 | x86 | ??? | ??? | ??? | ??? | ??? |
| Ubuntu | 15.04 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| Ubuntu | 14.04 | x86 | ??? | ??? | ??? | ??? | ??? |
| Ubuntu | 14.04 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| Ubuntu | 12.04 | x86 | ??? | ??? | ??? | ??? | ??? |
| Ubuntu | 12.04 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| Fedora | 22 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| Fedora | 21 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| Debian | 8.1 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| Debian | 8.1 | x86 | ??? | ??? | ??? | ??? | ??? |
| Debian | 7.0 | x86_64 | Linux i.broke.science 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u1 x86_64 GNU/Linux | Python 2.7.3 | No | 11/08/2015 | [a2447d0a](https://github.com/pycepa/pycepa/commit/a2447d0a3311a619fcdfb2798a64958d4035e153) |
| Debian | 7.0 | x86 | ??? | ??? | ??? | ??? | ??? |
| Debian | 6.0 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| Debian | 6.0 | x86 | ??? | ??? | ??? | ??? | ??? |
| CentOS | 7 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| CentOS | 6.5 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| CentOS | 6.5 | x86 | ??? | ??? | ??? | ??? | ??? |
| CentOS | 5.10 | x86_64 | ??? | ??? | ??? | ??? | ??? |
| CentOS | 5.10 | x86 | ??? | ??? | ??? | ??? | ??? |

## Windows Compatibility Tests
***TODO***

## OSX Compatibility Tests
***TODO***

***TODO: Add more platforms (OSX builds, Windows builds, more Linux distributions) when a release milestone is hit at some point***

## Notes on Linux Testing:
* Distribution - This is important, some distros are just plain fucking weird.
* Version - For versioned distros, we can run into more fucking weirdness between versions. For example, the build on 11/08/2015 worked on Debian 8 but not Debian 7.
* Architecture - we may run into weird dependency issues here. The more architectures we can test on, the better.
* uname -a - Important as different kernel versions may do things weirdly. The more coverage here, the better.
* python -V - also important, different python versions...
* Working? - Note if it works. If not, link this to an issue in the tracker.
* Date - due to pycepa being under constant development, its likely we will move fast and break shit. If we know when something worked, and when it doesn't, and keep this updated, we can solve regressions or compatibility issues faster.
* Commit - if we know the exact git commit it was on, we can also track regressions and bugs better :)

## Notes on Windows Testing
* Version - As we all know, Microsoft like to utterly fuck things up between different versions of Windows.
* Architecture - we may run into weird dependency issues here. The more architectures we can test on, the better. Now that we have Windows on fucking ARM...
* Build - Important as different build numbers may do things weirdly. The more coverage here, the better.
* python -V - also important, different python versions...
* Working? - Note if it works. If not, link this to an issue in the tracker.
* Date - due to pycepa being under constant development, its likely we will move fast and break shit. If we know when something worked, and when it doesn't, and keep this updated, we can solve regressions or compatibility issues faster.
* Commit - if we know the exact git commit it was on, we can also track regressions and bugs better :)