CLI Overview

The CLI tool is the primary interface for interacting with the wow-build-tools. It provides a number of commands for building and uploading your WoW addons. The CLI tool is written in Go and is available for Windows, macOS, and Linux.

## Installation

The [releases page](https://github.com/Mctalian/wow-build-tools/releases) contains pre-built binaries for Windows, macOS, and Linux on both arm and amd architectures. Download the appropriate binary for your platform and place it in a directory that is in your PATH.

## Usage

The main command is `wow-build-tools`. You can run `wow-build-tools --help` to see a list of available commands and flags.

```
Usage:
  wow-build-tools [command]

Available Commands:
  build       Builds a World of Warcraft addon
  completion  Generate the autocompletion script for the specified shell
  help        Help about any command
  update      Update wow-build-tools
  upload      A brief description of your command

Flags:
  -v, --debug     Enable debug output
  -h, --help      help for wow-build-tools
  -V, --verbose   Enable verbose output

Use "wow-build-tools [command] --help" for more information about a command.
```

### Build

The `build` command is used to build a World of Warcraft addon. It requires a `.toc` file to be present in the current directory.

```
This command packages the addon as specified via a pkgmeta file.

Usage:
  wow-build-tools build [flags]

Flags:
  -t, --topDir string         The top level directory of the addon (default ".")
  -r, --releaseDir string     The directory to output the release files. (default "./.release")
  -m, --pkgmetaFile string    Set the pkgmeta file to use. (Defaults to {topDir}/pkgmeta.yml, {topDir}/pkgmeta.yaml, or {topDir}/.pkgmeta if one exists.)
  -o, --keepPackageDir        Keep existing package directory, overwriting its contents.
  -s, --createNoLib           Create a stripped-down "nolib" package.
  -p, --curseId string        Set the CurseForge project ID for localization and uploading. (Use 0 to unset the TOC value)
  -w, --wowiId string         Set the WoWInterface project ID for uploading. (Use 0 to unset the TOC value)
  -a, --wagoId string         Set the Wago project ID for uploading. (Use 0 to unset the TOC value)
  -c, --skipCopy              Skip copying the files to the output directory.
  -e, --skipExternals         Skip fetching externals.
  -E, --forceExternals        Force fetching externals, bypassing the cache.
  -z, --skipZip               Skip zipping the package (and uploading).
  -d, --skipUpload            Skip uploading.
  -n, --nameTemplate string   Set the name template to use for the release file. Use "-n help" for more info.
  -l, --skipLocalization      Skip @localization@ keyword replacement.
  -L, --onlyLocalization      Only do @localization@ keyword replacement (skip upload to CurseForge).
  -S, --splitToc              Create a package supporting multiple game types from a single TOC file.
  -u, --unixLineEndings       Use Unix line endings in TOC and XML files.
  -g, --gameVersion string    Set the game version to use for uploading.
  -h, --help                  help for build

Global Flags:
  -v, --debug     Enable debug output
  -V, --verbose   Enable verbose output
```

#### Name Templates

The `nameTemplate` flag allows you to customize the name of the zip files as well as the file labels when uploading to an addon distribution platform.

```
Name Template Help:

        Set the package zip file name and upload file label. There are several string
        substitutions you can use to include version control and build type information in
        the file name and upload label.

        The default file name is "{package-name}-{project-version}{nolib}{classic}".
        The default upload label is "{project-version}{classic}{nolib}".

        To set both, separate with a ":", i.e, "{file template}:{label template}".
        If either side of the ":" is blank, the default will be used. Not including a
        ":" will set the file name template, leaving upload label as default.

        Tokens:
                {package-name}{project-revision}{project-hash}{project-abbreviated-hash}
                {project-author}{project-date-iso}{project-date-integer}{project-timestamp}
                {project-version}{game-type}{release-type}

        Flags:
                {alpha}{beta}{nolib}{classic}

        Tokens are always replaced with their value. Flags are shown prefixed with a dash
        depending on the build type.
```

