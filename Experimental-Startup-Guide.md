# Epoch Experimental Releases
These preview releases are the cutting edge of Epoch development and should be considered unstable, incomplete, subject to change, and generally not suited for production use. However, they are a fantastic way to see the latest updates to the language and surrounding tools.

## Downloading
Please see the [Releases](https://github.com/apoch/epoch-language/releases) page for the latest binaries. Experimental releases are generally tagged "pre-release" on the page. Stable downloads are also flagged if available.

## Installation
Preview releases generally consist of ZIP and VSIX files. See the release notes for your downloaded version for information on where to extract/install these files. Generally we recommend a path like `C:\Epoch\ReleaseNumber\` for the compiler and tools, and simply installing the VSIX (Visual Studio extension package) from the download location - it will automatically set up in the correct place.

## Using the Tools
The compiler can be used from the command line by itself. Simply run it with no arguments for help.

Visual Studio integration will automatically make a new project type available for creation, and associate any existing `.EPRJ` project files with Visual Studio. We recommend creating a new solution for first-time use. Build, debug, and syntax hints should all work right out of the box.

## Feedback
All feedback on the installation and usage of Epoch tools is welcome. Please file an [issue tracker](https://github.com/apoch/epoch-language/issues) report if you have any problems or suggestions.