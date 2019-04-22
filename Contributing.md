# Contributing to pyGSTi

The pyGSTi project uses a simple & flexible branching git
workflow. Members of the [pyGSTio group][pygstio] should use this
document as a guide to making contributions to the pyGSTi codebase.

_These guidelines do not apply to contributors outside of the
[pyGSTio group][pygstio]. If you're an external contributor to pyGSTi,
please refer to the
[general contributor guidelines][contributing.md]._

## Contents

[Workflow](#workflow)
* [Setting Up a Development Environment](#setting-up-a-development-environment)
* [Clone the pyGSTi Repository](#clone-the-pygsti-repository)
* [Install Development Dependencies](#install-development-dependencies)
* [Write Your Code](#write-your-code)
* [Running Tests](#running-tests)
* [Commit Your Changes](#commit-your-changes)
* [Update Your Branch](#update-your-branch)
* [Submit a Pull Request](#submit-a-pull-request)
* [Get some Feedback](#get-some-feedback)

[Minor Patches](#minor-patches)

[Documentation](#documentation)
* [Code & API Documentation](#code--api-documentation)
* [User Guides & Tutorials](#user-guides-examples--tutorials)
* [Developer Wiki](#developer-wiki)
* [Publications](#publications)

[Conventions](#conventions)
* [Repository](#repository)
* [Style](#style)
  * [Code Style](#code-style)
  * [Docstring Style](#docstring-style)
* [Organization](#organization)
* [Testing](#testing)

## Workflow

This section is a step-by-step guide to contributing code to the
pyGSTi project. You don't need to follow these steps to make a
contribution to pyGSTi, but if you're not sure how to use the
guidelines and [conventions](#conventions) of the project, you might
want to check the relevant heading in this section.

### Setting Up a Development Environment

*TODO*

### Clone the pyGSTi Repository

*TODO*

### Install Development Dependencies

*TODO*

### Write Your Code

*TODO*

### Running Tests

*TODO*

### Commit Your Changes

*TODO*

### Update Your Branch

*TODO*

### Submit a Pull Request

*TODO*

### Get some Feedback

*TODO*

## Minor Patches

For small changes to the pyGSTi codebase, internal contributors are
free to push their commits directly to [`develop`][branch:develop]
instead of making a [pull request](#submit-a-pull-request) for
review. The purpose of code reviews and pull requests is to make sure
that another pyGSTi developer is aware of what you're adding to the
codebase, so as a rule-of-thumb: **if someone would want to know about
what you're adding, make a pull request!**

Here are a few examples of changes that probably don't need a PR:
* Renaming local symbols
* Fixing a typo
* Adding or editing a docstring with minor information

Likewise, here are a couple of changes that would definitely need a PR:
* Refactoring something in a module or class namespace
* Adding or removing a feature
* Fixing a bug
* Making extensive changes to documentation across many units
* Adding a missing test case or fixing a broken test

## Documentation

We rely on our contributors to keep our documentation correct,
constistent, usable, and up-to-date. If you have additions or
corrections to add to our project's documentation, we have a couple of
resources available to you.

Issues relating to documentation should be tagged with the
[![label: docs][~docs]][docs] label in the
[issue tracker][issue-tracker].

### Code & API Documentation

When possible, pull requests that add features should include the
documentation for those features, and any revisions to a documented
unit should revise documentation accordingly.

If a function, class, or module has an outdated docstring, please fix
it and push the revised documentation directly to
[`develop`][branch:develop]. The only exceptions to this are patches
adding or fixing docstrings for a large number of units, which should
be accompanied by a pull request -- use your judgement.

Docstrings in pyGSTi will be parsed to compile the project's
documentation on [Read the Docs][readthedocs]. When adding or editing
docstrings, pay close attention to our
[docstring style conventions](#docstring-style).

### User Guides, Examples, & Tutorials

pyGSTi ships with a number of interactive tutorials and examples in
the form of Jupyter notebooks found in the
[`jupyter_notebooks`][notebooks] directory.

Developers are not expected to add tutorials or examples when adding
features, but may do so if they wish.

### Developer Wiki

(YOU ARE HERE)

The project developer wiki is a repository of general information
about pyGSTi. It's sort of a catch-all for documentation not covered
anywhere else.

When adding new wiki pages or editing existing documentation, let
other developers know by [creating a new issue][new-issue] in
[the issue tracker][issue-tracker] and assigning yourself.

If you are creating a new major section for the wiki, you should
manually add it to the [navigation menu](#navigation).

### Publications

*TODO*

## Conventions

This section details a few of the common development conventions
followed by pyGSTi developers. These are not absolute requirements for
contributing, but in some rare cases,
[contributions](#submit-a-pull-request) to the codebase may be
temporarily [rejected](#get-some-feedback) for breaking from
conventions. We really appreciate contributors making an effort to
follow these conventions and keep our codebase clean, clear, and
maintainable.

### Repository

The pyGSTi repository has three mainline branches:

* [`master`][branch:master] -- _the stable release branch_
* [`beta`][branch:beta] -- _the unstable pre-release branch_
* [`develop`][branch:develop] -- _the unstable development branch_

Developers merge their contributions into
[`develop`][branch:develop]. When changes are pushed to `develop`,
[CI][travisci] will lint the branch for syntax errors and run
[unit tests](#testing) on the development python version (3.7). If
this CI build succeeds, the changes will be automatically pushed to
[`beta`][branch:beta]. When the pyGSTi core developers make a new
release, they will manually merge it from `beta` into
[`master`][branch:master] and push a new tag.

pyGSTi developers use a typical branching workflow. To learn more, the
[git book][gitbook-branching] has a relevant section. But the gist of
it is this:

* Developers branch off of `develop` when creating topic branches
  * Topic branches for bugfixes should have names starting with
    `bugfix-`
  * Topic branches for features & enhancements should likewise start
    with `feature-`
* When merging back into `develop`, developers make a
  [pull request](#submit-a-pull-request) which should be reviewed by
  another developer.

### Style

*TODO*

#### Code Style

*TODO*

#### Docstring Style

*TODO*

### Organization

*TODO*

### Testing

*TODO*

[pygstio]: /pyGSTio
[contributing.md]: /pyGSTio/pyGSTi/blob/master/CONTRIBUTING.md
[issue-tracker]: /pyGSTio/pyGSTi/issues
[new-issue]: /pyGSTio/pyGSTi/issues/new
[branch:master]: /pyGSTio/pyGSTi/tree/master
[branch:beta]: /pyGSTio/pyGSTi/tree/beta
[branch:develop]: /pyGSTio/pyGSTi/tree/develop
[notebooks]: /pyGSTio/pyGSTi/tree/master/jupyter_notebooks

[travisci]: https://travis-ci.org/pyGSTio/pyGSTi/
[readthedocs]: https://pygsti.readthedocs.io/en/latest/index.html
[numpydoc]: https://numpydoc.readthedocs.io/en/latest/format.html
[gitbook-branching]: https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows

[~bug]: https://img.shields.io/badge/-bug-fc2929.svg
[bug]: /pyGSTio/pyGSTi/labels/bug
[~docs]: https://img.shields.io/badge/-docs-bfd4f2.svg
[docs]: /pyGSTio/pyGSTi/labels/docs
[~duplicate]: https://img.shields.io/badge/-duplicate-ccc.svg
[duplicate]: /pyGSTio/pyGSTi/labels/duplicate
[~enhancement]: https://img.shields.io/badge/-enhancement-84b6eb.svg
[enhancement]: /pyGSTio/pyGSTi/labels/enhancement
[~help-wanted]: https://img.shields.io/badge/-help_wanted-159818.svg
[help-wanted]: /pyGSTio/pyGSTi/labels/help%20wanted
[~invalid]: https://img.shields.io/badge/-invalid-e6e6e6.svg
[invalid]: /pyGSTio/pyGSTi/labels/invalid
[~question]: https://img.shields.io/badge/-question-cc317c.svg
[question]: /pyGSTio/pyGSTi/labels/question
[~wontfix]: https://img.shields.io/badge/-wontfix-fff.svg
[wontfix]: /pyGSTio/pyGSTi/labels/wontfix
