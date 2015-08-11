# This is where we list what it works on :)

***TODO: This table needs filling in once tests are ran***

| Operating System | Distribution | Version | Arch | uname -a | python -V | Working? | Date |----------|
|------------------|--------------|---------|--------------|----------|-----------|----------|
| Linux | Ubuntu | 15.04 | x86 | ??? | ??? | ??? | ??? |
| Linux | Ubuntu | 15.04 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | Ubuntu | 14.04 | x86 | ??? | ??? | ??? | ??? |
| Linux | Ubuntu | 14.04 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | Ubuntu | 12.04 | x86 | ??? | ??? | ??? | ??? |
| Linux | Ubuntu | 12.04 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | Fedora | 22 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | Fedora | 21 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | Debian | 8.1 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | Debian | 8.1 | x86 | ??? | ??? | ??? | ??? |
| Linux | Debian | 7.0 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | Debian | 7.0 | x86 | ??? | ??? | ??? | ??? |
| Linux | Debian | 6.0 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | Debian | 6.0 | x86 | ??? | ??? | ??? | ??? |
| Linux | CentOS | 7 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | CentOS | 6.5 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | CentOS | 6.5 | x86 | ??? | ??? | ??? | ??? |
| Linux | CentOS | 5.10 | x86_64 | ??? | ??? | ??? | ??? |
| Linux | CentOS | 5.10 | x86 | ??? | ??? | ??? | ??? |

***TODO: Add more platforms (OSX builds, Windows builds, more Linux distributions) when a release milestone is hit at some point***

Notes:
* OS - this refers to the Operating System (Linux, OSX, FreeBSD, Windows, whatever...). Ideally, we can support as many operating systems as possible. If Python will run on it, and its sane...
* Distribution - This is important, some distros are just plain fucking weird.
* Version - For versioned distros, we can run into more fucking weirdness between versions. For example, the build on 11/08/2015 worked on Debian 8 but not Debian 7.
* Architecture - we may run into weird dependency issues here. The more architectures we can test on, the better.
* uname -a - Important as different kernel versions may do things weirdly. The more coverage here, the better.
* python -V - also important, different python versions...
* Working? - Note if it works. If not, link this to an issue in the tracker.
* Date - due to pycepa being under constant development, its likely we will move fast and break shit. If we know when something worked, and when it doesn't, and keep this updated, we can solve regressions or compatibility issues faster.