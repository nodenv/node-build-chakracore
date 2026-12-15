# node-build-chakracore

[![Tests](https://img.shields.io/github/actions/workflow/status/nodenv/node-build-chakracore/test.yml?label=tests&logo=github)](https://github.com/nodenv/node-build-chakracore/actions/workflows/test.yml)
[![Latest GitHub Release](https://img.shields.io/github/v/release/nodenv/node-build-chakracore?label=github&logo=github&sort=semver)](https://github.com/nodenv/node-build-chakracore/releases/latest)
[![Latest npm Release](https://img.shields.io/npm/v/@nodenv/node-build-chakracore?logo=npm&logoColor=white)](https://www.npmjs.com/package/@nodenv/node-build-chakracore/v/latest)

node-build-chakracore is a [nodenv][] plugin (or more precisely, a [node-build][] plugin) that provides build definitions for [Node.js on ChakraCore][chakracore]:
Node.js running on Microsoft's ChakraCore JavaScript engine instead of V8.

> [!warning]
> node-chakracore is end-of-life and no longer receives releases or security fixes.
> These definitions are kept for historical use; installing any of them prints an end-of-life warning.

<!-- toc -->

- [Installation](#installation)
  - [Installing with Homebrew](#installing-with-homebrew)
  - [Installing with Git](#installing-with-git)
  - [Installing with npm](#installing-with-npm)
  - [Installing manually](#installing-manually)
- [Usage](#usage)
  - [Setting NODE_BUILD_DEFINITIONS](#setting-node_build_definitions)
  - [Passing a build definition directly](#passing-a-build-definition-directly)

<!-- tocstop -->

## Installation

### Installing with Homebrew

    brew install nodenv/nodenv/node-build-chakracore

> [!note]
> Requires adding `$(brew --prefix node-build-chakracore)/share/node-build` to `NODE_BUILD_DEFINITIONS`.

### Installing with Git

Installing node-build-chakracore as a nodenv plugin makes node-build aware of the ChakraCore build definitions automatically.

    git clone https://github.com/nodenv/node-build-chakracore.git "$(nodenv root)"/plugins/node-build-chakracore

To update it, run `git pull` in that directory, or use [nodenv-update][].

### Installing with npm

    npm install --global @nodenv/node-build-chakracore

> [!note]
> Requires adding `$(npm prefix --global)/lib/node_modules/@nodenv/node-build-chakracore/share/node-build` to `NODE_BUILD_DEFINITIONS`.
> See [setting NODE_BUILD_DEFINITIONS](#setting-node_build_definitions).

Keep in mind the risk of installing a nodenv plugin into a node that is itself managed by nodenv.
(You likely want to use your `system` node for this.)

### Installing manually

    git clone https://github.com/nodenv/node-build-chakracore.git
    cd node-build-chakracore
    ./install.sh

This installs the definitions into `/usr/local/share/node-build`.
Set the `PREFIX` environment variable to install elsewhere.
If that differs from node-build's own prefix, add it to `NODE_BUILD_DEFINITIONS`.

## Usage

Once node-build is aware of these definitions, they are listed by `nodenv install --list` and installed like any other version:

    nodenv install chakracore-10.13.0

### Setting NODE_BUILD_DEFINITIONS

`NODE_BUILD_DEFINITIONS` is a colon-separated list of paths that node-build searches for build definitions.
Add node-build-chakracore's `share/node-build` directory to it, for example in your `.bashrc`:

    export NODE_BUILD_DEFINITIONS="$NODE_BUILD_DEFINITIONS:/path/to/node-build-chakracore/share/node-build"

Or only when needed:

    NODE_BUILD_DEFINITIONS=/path/to/node-build-chakracore/share/node-build nodenv install --list

### Passing a build definition directly

Both `nodenv install` and `node-build` accept a path to a definition file in place of a version name:

    nodenv install /path/to/node-build-chakracore/share/node-build/chakracore-10.13.0

[chakracore]: https://github.com/nodejs/node-chakracore
[nodenv]: https://github.com/nodenv/nodenv
[node-build]: https://github.com/nodenv/node-build
[nodenv-update]: https://github.com/nodenv/nodenv-update
