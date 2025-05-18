# Build Instructions

## Dependencies

This program is built using CMake. To build it please install the following packages for your repo.

- Qt6
  - Core
  - Modules
  - SQL
  - Tests (to be able to run tests)
  - Gui
- fmt
- cmake
- some kind of build tool (I recommend ninja-build)

## Build

To download and build this code (assuming you have the dependencies installed) run:

```sh
git clone https://github.com/supersliser/QTDecisionMaker.git ./DecisionMaker
cd DecisionMaker
cmake -G Ninja -B build .
cd build
ninja
```

This will build the full program as well as the tests. To run the tests run `./Tests`. To run the main program, run `./QTDecisionMaker`

## Automated Build and Cross Compilation

Whenever a breaking-bug fix, minor build or major build is pushed to the `production` branch, GitHub will automatically build a Linux and windows package and store this in the relative [GitHub Action](https://github.com/supersliser/QTDecisionMaker/actions). This builds 2 versions of the program, a Linux build, and a windows build. I will usually add these to the [Releases](https://github.com/supersliser/QTDecisionMaker/releases) section of the GitHub Page after they are built, but if you want to be slightly annoying and sprint to the freshest version, feel free to download directly from the GitHub action.

The most recent build status can also be seen on the [README](https://github.com/supersliser/QTDecisionMaker/blob/main/README.md) on GitHub.

The configuration responsible for each build can be found in `./github/workflows`. These are .yml files which explain to GitHub what to install in order to build these packages.

> [!NOTE]
> It is perhaps interesting to note that the configuration responsible for the automated Linux build uses Ubuntu, however, early versions of this were also tested on fedora.
