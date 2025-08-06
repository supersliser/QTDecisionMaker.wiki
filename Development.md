# Development

A list of guidelines to help development as well as track general development plans.

## Project Structure

The project holds a pretty simple structure:

- [`.github/`](#.github)
- [`include/`](#include)
  - [`/DataTypes/`](#datatypes)
- [`src/`](#src)
- [`tests/`](#tests)
- [`ui/`](#ui)
- [`.gitignore/`](#gitignore)
- [`CMakeLists.txt`](#cmakelists)
- [`README.md`](#readme)
- [`vcpkg.json`](#vcpkg)

#### github

This folder contains build configurations for GitHub actions, they shouldn't be edited without letting @supersliser know directly and receiving approval.

#### include

This folder contains all the header files created by and used for this project. All header files should have a matching [code](#src) file which defines the functionality of that class. The exception to this rule is [data types](#datatypes) due to their limited programmatic design. They are almost just POD classes.

#### DataTypes

This subfolder contains all the header files for the default DataTypes supported by columns in DecisionMaker. It is worth noting that in the [Roadmap](#roadmap), there are plans to change this system to allow the definition of custom data types, however, this remains impossible until data types have had all functionality established.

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

The following rules should be applied to aspects of development.

- All private functions and slot identifiers should be prefixed with _

```cpp
void _privateFunction() {}
void publicFunction() {}
```

- When spaces are needed in variable or function identifiers, use camelCase when dealing with spaces, use underscored when dealing with prefixes, postfixes or categories.

```cpp
int thisIsAName;
int m_thisIsAName;
int m_new_Name;
int m_old_Name;
```

The first character in a variable or function identifier should be lower-case. The names of classes should begin with an upper-case character.

- The identifier for a member variable of a class should be prefixed with m_

- The identifier for a static member variable of a class should be prefixed with s_

## Recommended Development Tools / Knowledge

You do not have to follow any of this advice, this is just what I use for development

- neovim for markdown

- clion for c development

- QtCreator for UI development

- git (obviously) for github management

- ninja for building

## Versioning

When versioning files, the following predicates should be used to decide version numbers.

If:

- The edit was requested by a sub-issue.
- The edit does not create any new files, only edits existing files.
- Fixes a small, inconsequential bug.
- Would not need to be urgently released as a new version.
- Would be the equivalent of a weekly update in Destiny 2
Then that is a patch fix and should take the least significant digit of a version `0.0.x`

When an update with this version number is released, the production branch should not be updated unless the fix will stop a breaking error that has been reported by end users.

If:

- The edit was a part of a main issue.
- The edit creates new files.
- The edit adds new features.
- The edit seems pretty cool, but doesn't change the program in any massive way.
- Would be the equivalent of a new season in Destiny 2
Then this update is a minor version and should take the middle digit of a version `0.x.0`

When an update with this version number is released, the production branch should be updated with new builds.

If:

- The edit was a part of a milestone
- The edit creates new concepts
- The edit adds new sets of features
- The edit changes the program in a massive way
- Would be the equivalent of a new DLC in Destiny 2
Then this update is a major version and should take the most significant digit of a version `x.0.0`

When an update with this version number is released, the production branch, wiki and README should be updated.

## Roadmap

The most up-to-date roadmap can be found in the [Milestones](https://github.com/supersliser/QTDecisionMaker/milestones) which will have issues associated with it, these are specific ideas and features that need to be added. While the milestones are categories of changes to be made.

Current plans for development:

-[ ] Fully implement datatypes to allow for auto-formatting and colouring based on predicates
  - This will involve the development of custom datatypes.
-[x] Update the wiki

-[ ] Implement a full menu bar at the top of the window

-[x] Implement storable settings and configs

-[ ] Implement a system to allow for multiple opinions on issues, all of which can be given different weightings
