# Development

A list of guidelines to help development as well as track general development plans.

## Project Structure

The project holds a pretty simple structure:

- [`.github/`](#.github) 
- [`include/`](#include)
  - [`/DataTypes/`](#DataTypes)
- [`src/`](#src)
- [`tests/`](#tests)
- [`ui/`](#ui)
- [`.gitignore/`](#gitignore)
- [`CMakeLists.txt`](#CMakeLists)
- [`README.md`](#README)
- [`vcpkg.json`](#vcpkg)


#### github

This folder contains build configurations for GitHub actions, they shouldn't be edited without letting @supersliser know directly and receiving approval.

#### include

This folder contains all the header files created by and used for this project. All header files should have a matching [code](#src) file which defines the functionality of that class. The exception to this rule is [data types](#DataTypes) due to their limited programmatic design. They are almost just POD classes.

#### DataTypes

This subfolder contains all the header files for the default DataTypes supported by columns in DecisionMaker. It is worth noting that in the [Roadmap](#Roadmap), there are plans to change this system to allow the definition of custom data types, however, this remains impossible until data types have had all functionality established.

#### src

This folder contains all code files created by and used for this project. All code files should have a matching [header](#include) file which defines the structure of that class.

#### tests

This folder contains the base test class definition inside of `./test_main.h` as well as all of the different test implementations split into multiple suits. A new file should define a new suite of tests to be run. I would like to switch this to use Google Tests one day but that will require a lot of effort and, well, I don't have that much effort available.

#### ui

This folder contains the UI definition for the base `TableViewerWindow` class made with Qt Creator.

> [!NOTE]
> Most of the UI is created programmatically, therefore, the need for this file will be reduced until it is not needed at all.

#### gitignore

This is a generic file from git which defines a list of folders and files that should not be saved into commits with GitHub. The file is currently considered to ignore all CMake and build leftovers as well as QTCreator and CLion left overs such as `.idea` folders.

#### CMakeLists

This file explains how to get the packages which are needed to build the program. It also defines exactly how to build the program and what to build from it. In our case, it defines 2 programs:

- QTDecisionMaker - The primary program that you would use.
- Tests - The tests compiled to be used by developers.

As of such, the CMakeLists file also tells the program to depend on 2 libraries:

- fmt - for formatting strings.
- Qt - for the Gui.

#### README

This is the file that is visible at the bottom of the GitHub page when it is first opened.

#### vcpkg

Much like the [.github](#.github) folder, this file contains a configuration required by the Windows build action on GitHub. This enables VCPKG to download the correct dependencies before building. As with the build config files, this file should not be edited without @supersliser's express permission.

## Code Formatting

## Recommended Development Tools / Knowledge

## Versioning

## GitHub usage

## Roadmap
