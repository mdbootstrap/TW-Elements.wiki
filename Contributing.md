# Contributing

## Introduction
First of all, thank you very much for your contribution!

This document will introduce something you should know before making some contributions to **perfect-scrollbar**. I'll try to explain as easy as possible. If there are something missed or not well-documented, please let me know.

Email: noraesae@yuiazu.net

## Directory Structure
Please don't edit files in the `min` subdirectory as they are generated via Grunt. You'll find source code in the `src` subdirectory!

`examples` directory is for the example sources. If you have any example with a new feature, please add the example in the directory.

## Code Conventions
Regarding code style like indentation and whitespace, **follow the conventions you see used in the source already.**

Basically, I try to follow [Douglas Crockford's JavaScript Code Conventions](http://javascript.crockford.com/code.html).

You can check you're coding right with `grunt jshint` for JavaScript and `grunt csslint` for CSS, or just `grunt lint`.

## Getting Started
First, ensure that you have the latest [Node.js](http://nodejs.org/) and [npm](http://npmjs.org/) installed.

Test that Grunt's CLI is installed by running `grunt --version`.  If the command isn't found, run `npm install -g grunt-cli`.  For more information about installing Grunt, see the Grunt's [getting started guide](http://gruntjs.com/getting-started).

If `grunt-cli` is installed, follow the steps below.

1. Fork and clone the repo.
1. Run `npm install` to install all dependencies (including Grunt).
1. Run `grunt lint` or `grunt build` to check if Grunt works well.

Assuming that you don't see any red, you're ready to go.

## Linting Sources

You can use `grunt lint` command to lint the source files. If there're warnings with the command, it means that there are something that don't fit into the conventions. Please modify the source to fit into the conventions.

## Minifying Sources

You can use `grunt build` command to minify the source files.

**you should not include the minified source files in the pull request**.

Minification of the source files will be done when the commit is merged or the new version is released, so please don't include them in the commit. If minified source files are included in the commit, the conflict will easily occur and the commit will not be merged automatically.

Please make the commit and pull request with changes except `min` directory.

## Submitting pull requests

1. Create a new branch. Working in your `master` branch is okay, but not recommended.
1. Modify the sources.
1. Run `grunt lint` to see if the code fit into the code conventions. Repeat steps 2-3 until done.
1. Update the documentation to reflect any changes.
1. Create examples if needed.
1. Push to your fork and submit a pull request.

For further information about pull requests, please refer to GitHub's [Using Pull Requests](https://help.github.com/articles/using-pull-requests).

## Code Review

When the pull request is created, anyone can review the source code. After the review is finished and the patch doesn't have any problem, it'll be merged.

## Conclusion

The process looks somewhat difficult, but it's necessary to avoid maintanance issues and make the code easy to read and use.

If there is any opinion or question, please feel free to contact me.

Email: noraesae@yuiazu.net