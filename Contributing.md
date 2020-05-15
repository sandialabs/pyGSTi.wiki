# Contributing to pyGSTi

This document serves to describe some of the common practices,
procedures, and conventions followed by pyGSTi developers. Members of
the [pyGSTio group][pygstio] should use this document as a guide to
making contributions to the pyGSTi codebase.

Don't think of these guidelines as _rules._ They won't be enforced and
are subject to change. Rather, consider them _tips_ on how to make
developing pyGSTi easier and more fruitful for everyone involved.

_These guidelines do not apply to contributors outside of the
[pyGSTio group][pygstio]. If you're an external contributor to pyGSTi,
please refer to the
[general contributor guidelines][contributing.md]._

_Elements of this guide have been adapted from the
[Ruby on Rails contributor guide][rails-guide]._

## Contents

[Workflow](#workflow)
* [Setting Up a Development Environment](#setting-up-a-development-environment)
* [Clone the pyGSTi Repository](#clone-the-pygsti-repository)
* [Install Development Dependencies](#install-development-dependencies)
* [Write Your Code](#write-your-code)
* [Write Tests](#write-tests)
* [Commit Your Changes](#commit-your-changes)
* [Running Tests](#running-tests)
* [Update Your Branch](#update-your-branch)
* [Push Your Branch](#push-your-branch)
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
  * [Releases](#releases)
* [Style](#style)
  * [Code Style](#code-style)
  * [Docstring Style](#docstring-style)
  * [Useful Tools](#useful-tools)
* [Organization](#organization)
* [Testing](#testing)
  * [Unit Tests](#unit-tests)
  * [Functional Tests](#functional-tests)
  * [Integration Tests](#integration-tests)
  * [Regression Tests](#regression-tests)
  * [Continuous Integration](#continuous-integration)

## Workflow

This section is a step-by-step guide to contributing code to the
pyGSTi project. You don't need to follow these steps to make a
contribution to pyGSTi, but if you're not sure how to use the
guidelines and [conventions](#conventions) of the project, you might
want to check the relevant heading in this section.

pyGSTi developers use a simple & flexible
[branching git workflow][gitbook:branching]. This section will explain
in detail how to you can use this workflow when making a contribution
to pyGSTi.

### Setting Up a Development Environment

pyGSTi developers may use whatever operating system they choose, but
out of convenience, this guide will use example commands for Linux and
OS X platforms.

If you don't have **python 3.7**, **pip**, and **git** installed,
install them using your OS's package manager.

You'll need to have **python 3.7** installed. Check your python
version and ensure you're using at least 3.7:

```console
$ python3 -V
Python 3.7.2
```

pyGSTi developers use **git** to collaborate on development. If you
haven't used git before, you may want to take a moment to
[learn about git][gitbook] -- or at the very least, go through
[first-time git setup][gitbook:setup].

You may also want to take a moment to
[configure your editor or IDE](#useful-tools).

### Clone the pyGSTi Repository

To be able to contribute code, you need to clone the pyGSTi
repository:

```console
$ git clone https://github.com/pyGSTio/pyGSTi.git
```

pyGSTi uses [the unstable `develop` branch](#repository) for active
development. Switch to it now:

```console
$ cd pyGSTi/
$ git checkout develop
```

From `develop`, you should switch to a [topic branch](#repository) for
your work. Name it something descriptive, starting with `feature-` or
`bugfix-` if you're working on a new feature or a bugfix,
respectively:

```console
$ git checkout -b feature-my-feature
```

If your branch is associated with a specific issue in the
[issue tracker][issue-tracker], it can be helpful to prefix the branch
name with the number of that issue (i.e. `42-bugfix-fixing-bug` for a
branch fixing bug #42 in the tracker.) This helps contributors track
progress on specific issues, and lets maintainers know when an old
branch can be safely deleted.

This branch will only exist locally on your machine until you
[push it to the remote repository](#push-your-branch), so don't worry
about making changes that could mess up other developers' work.

### Install Development Dependencies

You'll most likely want to create and activate a **python**
[virtual environment][python:venv] to manage pyGSTi and its
dependencies:

```console
$ python3 -m venv local/3.7
$ source local/3.7/bin/activate
```

_(These commands may vary depending on your python version and shell)_

pyGSTi has a number of optional dependencies. In order to
[run all tests](#running-tests), developers should install pyGSTi with
**all** optional dependencies with **pip**:

```console
$ pip install -e .[complete]
```

### Write Your Code

Now you can get down to business and add/edit code. Since you're on
your own branch, you're free to write whatever you want, but if you're
planning on submitting your change back for inclusion in pyGSTi, keep
a few things in mind:

* Code [pythonically][python:style]!
* [Document](#code--api-documentation) what you write, and update
  documentation for everything affected by your contribution.
* Try to follow our [conventions](#conventions) for organization,
  style, and documentation.
* Include [tests](#write-tests) that fail without your code, and pass
  with it.

### Write Tests

You should always write tests for any code you write. We use the
python [built-in `unittest` module][python:unittest] with
[nose][nose].

pyGSTi keeps its tests under
[`test/test_packages`][test-packages]. Add your tests to the
appropriate sub-module under `test_packages`.

Many developers find it useful to write tests first, then write
implementations that pass their tests; this is called
[test-driven development][tdd] and is a useful strategy, but can be
tricky in practice. By no means is test-driven development required to
contribute to pyGSTi.

### Running Tests

It's important to run regression tests to make sure you haven't
accidentally broken existing functionality in pyGSTi. The full suite
of tests can take a long time to run, but it's not customary to run
all tests before pushing changes. As a compromise, test what your code
obviously affects. If all tests pass, that's enough to make a
[pull request](#submit-a-pull-request). We use
[TravisCI](#continuous-integration) to run the full test suite on each
pull request as a safety net.

#### All Tests

To run all tests:

```console
$ nosetests test/test_packages
```

#### For a Particular Component

To run tests for a specific unit:

```console
$ nosetests test/test_packages/my_package/testMyFeature.py
```

### Commit Your Changes

When you've written something you're happy with (more-or-less),
_stage_ the files with your changes and _commit_ your changes with
git:

```console
$ git add packages/pygsti/my_package/*
$ git commit
```

This will open up your text editor where you can write a _commit
message_ describing what you've changed. Use this message to tell
other developers what you did.

A good commit message looks like this:

```
Short summary (ideally 50 characters or less)

More detailed description, if necessary. It should be wrapped to
72 characters. Try to be as descriptive as you can. Even if you
think that the commit content is obvious, it may not be obvious
to others. Add any description that is already present in the
relevant issues; it should not be necessary to visit a webpage
to check the history.

The description section can have multiple paragraphs.

Code examples can be embedded by indenting them with 4 spaces:

    def Y(f):
        def apply(y):
            return f(lambda *args: y(y)(*args))
        return (lambda x: x(x))(apply)
    fac = lambda f: lambda n: (1 if n<2 else n*f(n-1))
    Y(fac)(10)  # 10! = 3628800

You can also add bullet points:

- make a bullet point by starting the line with a dash (-)
  or an asterisk (*)

- wrap lines at 72 characters, and indent any additional lines
  with 2 spaces for readability
```

Alternatively, for small commits, you can just write a summary
message:

```console
$ git commit -a -m "Updated version number to v2.7.1.8"
```

If you're finding it tiresome to write long commit messages describing
all your changes, consider making smaller commits more often.

#### Undoing Commits

If you commit something and regret it later, you can roll it back:

```console
$ git reset HEAD~
```

(`HEAD~` is a shortcut for "the commit before last". You could go back
further with something like `HEAD~3` to revert the last three
commits.)

Now your last commit is gone. Your changed files are still there, but
unstaged. If you want, you can roll back the files, too:

```console
$ git checkout packages/pygsti/my_package
```

Be careful changing the past, though. Changing the history of a branch
is all fine and dandy when it's only on your local machine, but **you
shouldn't erase commits you've pushed to a remote repository!** Other
developers might have used your committed changes in their own
work. By changing history, you're pulling the rug out from under them!
Don't be surprised if you get some angry emails...

### Update Your Branch

Somebody else might have made changes to pyGSTi while you were
busy. Apply them to your local copy of `develop`:

```console
$ git checkout develop
$ git pull --rebase
```

Now reapply your patch on top of the latest changes:

```console
$ git checkout feature-my-feature
$ git rebase develop
```

Git will tell you if it finds a _conflict_ -- that is, if you and
somebody else changed the same thing, and git can't figure out which
one should really be there. You'll need to manually go to the
conflicting code and resolve the conflict yourself, then continue with
`git rebase --continue`.

Once any conflicts are resolved, you should probably
[run tests](#running-tests) again to make sure the new changes haven't
broken your code's functionality. If they pass, your changes are ready
to be added to pyGSTi.

### Push Your Branch

If you haven't already, push your changes:

```console
$ git push -u origin feature-my-feature
```

Now your local changes are mirrored in a branch on the remote git
repository. You can still [make more changes](#commit-your-changes) if
you want; they won't be sent to the remote branch until the next time
you push.

You can push to your topic branch as often as you like -- and if
you're looking at a branch another developer is working on, you should
be aware that _they_ will push to that branch as often as _they_
like. You usually shouldn't push any changes to `develop` except
[under certain circumstances](#minor-patches), and ordinary developers
[cannot push](#repository) directly to `master` or `beta`. If you want
to add your changes to these mainline branches, use a
[pull request](#submit-a-pull-request).

### Submit a Pull Request

Ready to submit your contribution for inclusion in pyGSTi? Create a
pull request. This tells other developers you're finished with the
thing you're working on and want to merge it into the mainline. Making
a pull request also signals to other developers that code in the
mainline has changed (or is about to), so pull requests are also a
standard way to indicate to warn developers that there will be changes
for them to integrate into their own work.

To create a pull request, navigate to the
[the pyGSTi Github page][pygsti]. Under the _Pull requests_ tab, press
[_New pull request_][compare] in the upper-right-hand corner. You
probably want to merge into `develop`, so set the _base_ branch to
`develop` and set the _compare_ branch to your topic branch using the
pull-down menus, then press _Create pull request_.

Check over the changesets and make sure they're the changes you want
to merge. Fill in some details about your potential patch including a
meaningful title. When finished, press _Create pull request_. The core
developers will be notified, and will review your submitted pull
request before long.

### Get some Feedback

When you make a pull request, a core developer will assign themself to
the request and review your patch. They'll make sure it passes tests
(and therefore doesn't break necessary functionality) and conforms to
pyGSTi's [conventions](#conventions). Code reviews are necessary to
make sure that developers don't accidentally break things, but also as
a way for the core developers to keep track of the changes happening
to pyGSTi.

If everything checks out, your reviewer will then merge your patch
into `develop` (or whichever branch you're merging into). If things
_don't_ totally check out, the developer reviewing your pull request
will leave a comment with suggestions for changes they'd like you to
make. Some suggestions can be matters of opinion -- feel free to
discuss these things in the pull request comments. Use your judgment
and be reasonable. In any case, once your reviewer is satisfied, they
will merge your patch. Great! Now you can go back to step 1. Lather,
rinse, repeat.

The core development team is small and has many very important things
to do, probably. If it's been a while since you submitted your pull
request and no-one's been assigned as a reviewer,
[shoot them an email][email] to let them know.

#### Merging Your Own Pull Request

Circumstances can vary. You may have a patch that needs to be merged
_now_, due to, say, time constraints or some other external factor. If
you've got a good reason, you can certainly skip the code review and
merge it into `develop` yourself. But don't make a habit of it. Use
your judgment.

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

There's also another alternative: if you're making a reasonably minor
change that other developers should still be made aware of, consider
making a [pull request](#submit-a-pull-request) and
[merging it yourself](#merging-your-own-pull-request). That way, you
can still give other developers a way to keep track of what you've
changed.

## Documentation

We rely on our contributors to keep our documentation correct,
consistent, usable, and up-to-date. If you have additions or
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
be accompanied by a pull request -- use your judgment.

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

The pyGSTi repository uses three mainline branches:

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
[git book][gitbook:branching] has a relevant section. But the gist of
it is this:

* Developers branch off of `develop` when creating topic branches
  * Topic branches for bugfixes should have names starting with
    `bugfix-`
  * Topic branches for features & enhancements should likewise start
    with `feature-`
* When merging back into `develop`, developers make a
  [pull request](#submit-a-pull-request) which should be reviewed by
  another developer.

#### Releases

[Releases][releases] of pyGSTi are hosted on [PyPI][pypi] and are
numbered using [semantic versioning](Versioning). Developers should
follow the [release guide](Release) when preparing to deploy a new
release of pyGSTi.

### Style

Keeping pyGSTi written in a consistent style makes code easier to
read, easier to understand, easier to debug, and easier to
maintain. [Pull requests](#submit-a-pull-request) will **not** be
rejected for failing to meet style guidelines;
[TravisCI](#continuous-integration) will lint style on pull requests,
but a failed style lint will not fail the build. However, releases are
required to meet style guidelines, so your code may be automatically
formatted before being included in a release.

No one would reasonably expect any developer to code with consistent
style on their own. Instead, we strongly encourage developers to
[configure their editors](#useful-tools) with the configurations we
supply.

#### Code Style

pyGSTi follows the [PEP8 style guide][pep8], with a few notable exceptions:

| [Code][pep8-codes] | Error description                                             | Reason for ignoring                                     |
|--------------------|---------------------------------------------------------------|---------------------------------------------------------|
| E265               | block comment should start with '# '                          | `autopep8` will not fix instances of commented-out code |
| E266               | too many leading '#' for block comment                        | Useful for indicating commented-out code                |
| E402               | module level import not at top of file                        | Used for a few workarounds to python 2-3 compatibility  |
| E501\*             | line too long (> 79 characters)                               | Extended limit to 120 characters, see footnote          |
| E701               | multiple statements on one line (colon)                       | More readable for scientific programming                |
| E702               | multiple statements on one line (semicolon)                   | ''                                                      |
| E704               | multiple statements on one line (def)                         | ''                                                      |
| E722               | do not use bare except, specify exception instead             | Mostly harmless                                         |
| E741               | do not use variables named 'l', 'O', or 'I'                   | Mostly harmless                                         |
| W503               | line break before binary operator                             | Mutually exclusive with W504 (after binary operator)    |
| W605               | invalid escape sequence 'x'                                   | Used in LaTeX samples                                   |
| [F401][f8-codes]   | module imported but unused                                    | Major namespace refactor planned, TBD                   |
| [F403][f8-codes]   | 'from module import *' used; unable to detect undefined names | ''                                                      |
| [F405][f8-codes]   | name may be undefined, or defined from star imports: module   | ''                                                      |

_\*still enforced, with an extended length limit of 120 characters_

#### Docstring Style

pyGSTi uses the [numpydoc][numpydoc] docstring style convention.

#### Useful Tools

pyGSTi includes configuration for [flake8][flake8] linting and
[editorconfig][editorconfig], which can be used by your editor to
highlight errors and automatically apply basic formatting on save. We
recommend all pyGSTi contributors take 5 minutes to configure their
editors to use the included configurations.

If you use one of the following editors, there are a few packages or
plugins that you may want to install to use the configurations we
supply:

* emacs packages:
  * [editorconfig](https://melpa.org/#/editorconfig)
  * [elpy](https://melpa.org/#/elpy) for flake8 (and other useful tools)
  * [py-autopep8](https://melpa.org/#/py-autopep8)
* vim plugins:
  * [editorconfig-vim](https://github.com/editorconfig/editorconfig-vim#readme)
  * [vim-flake8](https://github.com/nvie/vim-flake8#readme)
  * Set `formatprg=autopep8` in your vimrc to use autopep8 as a formatter
* Visual Studio Code:
  * [EditorConfig for VS Code](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)
  * If installed, flake8 is [enabled by default](https://code.visualstudio.com/docs/python/linting#_flake8)
  * Set `"python.formatting.provider": "autopep8"` to use autopep8 as a formatter
* PyCharm:
  * Ships with EditorConfig.
  * No flake8 or autopep8 support is available, but may be configured as external tools.
* atom plugins:
  * [atom-editorconfig](https://github.com/sindresorhus/atom-editorconfig#readme)
  * [linter-flake8](https://github.com/AtomLinter/linter-flake8)
  * [atom-python-autopep8](https://github.com/markbaas/atom-python-autopep8)
* Sublime Text packages:
  * [editorconfig-sublime](https://github.com/sindresorhus/editorconfig-sublime#readme)
  * [SublimeLinter](https://github.com/SublimeLinter/SublimeLinter) + [SublimeLinter-flake8](https://github.com/SublimeLinter/SublimeLinter-flake8)
  * [pythonpep8autoformat](https://bitbucket.org/StephaneBunel/pythonpep8autoformat)

pyGSTi also includes an [auto-formatter script][autoformat.sh] that
wraps [`autopep8`][autopep8]. Developers can use this to automatically
format a given file or module. Be advised that this script will only
fix minor style errors like whitespace. Semantic errors must be fixed
manually.

### Testing

pyGSTi includes a range of static tests which developers can use to
ensure that new changes don't break functionality in unexpected ways.

#### Unit Tests

Most pyGSTi units should have unit tests. Generally, unit tests
should:

* Assert tested code is _correct_ by checking the results of a test
  against an expected state
* Assert tested code is _complete_ by testing all expected
  functionality of the covered unit
* Avoid testing functionality of other units by [mocking][python:mock]
  where applicable
* Check that the covered unit raises any and all expected exceptions
  whenever it should
* Cover edge cases
* Run fairly quickly (usually no more than 0.1 seconds per test)

Some things don't need unit tests. These include:

* Throw-away or placeholder code
* Code interacting with external systems (see
  [integration tests](#integration-tests))
* GUI code
* Jupyter notebooks

But the above list is not exhaustive. Use your judgment, and when in
doubt, test it.

Patches submitted as [pull requests](#submit-a-pull-request) should
_add_ unit tests for new functionality and _change_ unit tests for
changing functionality. Code that doesn't need unit tests should be
[excluded from coverage analysis][coverage:exclude].

#### Functional Tests

In addition to unit tests, pyGSTi contains functional tests, which
simply check that a particular use case works as expected. Functional
tests treat the underlying unit(s) as a "black box" and should avoid
[mocking][python:mock] any functionality below the tested case.

Functional tests are not required, but developers may wish to add them
as an additional safety net to catch future changes altering the way a
user interacts with their code.

#### Integration Tests

Any new feature that relies on an external system or API should
include integration tests and a documented test procedure.

For now, pyGSTi has no such features, nor is it expected to.

#### Regression Tests

pyGSTi has several objects that it can serialize to the disk. As the
project grows, those file formats change, so tests are needed to check
if things serialized with an old version can still be read. We call
these "regression tests," which is a small but convenient abuse of
terminology.

Patches that cause regression tests to fail should update the
[legacy I/O adapter][legacyio.py] in order to be able to load older
versions.

#### Continuous Integration

pyGSTi uses [TravisCI][travisci] to automatically run tests and
generate reports. When code is pushed to the pyGSTi repository, a new
CI build is started automatically. The specific script run by CI
depends on the branch.

On `develop`, TravisCI will:

1. Lint the code for critical errors (syntax errors & undefined names)
2. Lint the code for [style](#code-style)
   * This is for information only and **will not** cause the build to
     fail
3. Run unit tests on all supported python versions (3.5, 3.6, 3.7, 3.8)
4. Push the changes to `beta`
   * This is not run for pull requests

On `beta` and `master`, TravisCI will:

1. Lint the code for both critical errors and [style](#code-style)
   * Failing this **will** cause the build to fail
2. Run unit tests on all supported python versions (3.5, 3.6, 3.7, 3.8)
3. Run system tests on the minimum supported python version (3.5)

[Pull requests](#submit-a-pull-request) will run the CI routine for
the branch being merged into.

[autoformat.sh]: /pyGSTio/pyGSTi/blob/master/scripts/autoformat.sh
[branch:beta]: /pyGSTio/pyGSTi/tree/beta
[branch:develop]: /pyGSTio/pyGSTi/tree/develop
[branch:master]: /pyGSTio/pyGSTi/tree/master
[compare]: /pyGSTio/pyGSTi/compare/develop...
[contributing.md]: /pyGSTio/pyGSTi/blob/master/CONTRIBUTING.md
[email]: mailto:pygsti@sandia.gov
[issue-tracker]: /pyGSTio/pyGSTi/issues
[legacyio.py]: /pyGSTio/pyGSTi/blob/master/packages/pygsti/io/legacyio.py
[new-issue]: /pyGSTio/pyGSTi/issues/new
[notebooks]: /pyGSTio/pyGSTi/tree/master/jupyter_notebooks
[pygsti]: /pyGSTio/pyGSTi
[pygstio]: /pyGSTio
[releases]: /pyGSTio/pyGSTi/releases
[test-packages]: /pyGSTio/pyGSTi/tree/master/test/test_packages

[autopep8]: https://github.com/hhatto/autopep8
[coverage:exclude]: https://coverage.readthedocs.io/en/coverage-4.2/excluding.html
[editorconfig]: https://editorconfig.org/
[f8-codes]: http://flake8.pycqa.org/en/latest/user/error-codes.html
[flake8]: http://flake8.pycqa.org/en/latest/
[gitbook:branching]: https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows
[gitbook:setup]: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup
[gitbook]: https://git-scm.com/book/en/v2
[nose]: https://nose.readthedocs.io/en/latest/
[numpydoc]: https://numpydoc.readthedocs.io/en/latest/format.html
[pep8-codes]: https://pycodestyle.readthedocs.io/en/latest/intro.html#error-codes
[pep8]: https://www.python.org/dev/peps/pep-0008/
[pypi]: https://pypi.org/project/pyGSTi/
[python:mock]: https://docs.python.org/3/library/unittest.mock.html
[python:style]: https://docs.python-guide.org/writing/style/
[python:unittest]: https://docs.python.org/3/library/unittest.html
[python:venv]: https://docs.python.org/3/tutorial/venv.html
[rails-guide]: https://edgeguides.rubyonrails.org/contributing_to_ruby_on_rails.html
[readthedocs]: https://pygsti.readthedocs.io/en/latest/index.html
[tdd]: https://www.obeythetestinggoat.com/pages/book.html#toc
[travisci]: https://travis-ci.org/pyGSTio/pyGSTi/

[~bug]: https://img.shields.io/badge/-bug-ff4444.svg
[bug]: /pyGSTio/pyGSTi/labels/bug
[~docs]: https://img.shields.io/badge/-docs-33b5e5.svg
[docs]: /pyGSTio/pyGSTi/labels/docs
[~duplicate]: https://img.shields.io/badge/-duplicate-ccc.svg
[duplicate]: /pyGSTio/pyGSTi/labels/duplicate
[~enhancement]: https://img.shields.io/badge/-enhancement-00c851.svg
[enhancement]: /pyGSTio/pyGSTi/labels/enhancement
[~help-wanted]: https://img.shields.io/badge/-help_wanted-aa66cc.svg
[help-wanted]: /pyGSTio/pyGSTi/labels/help%20wanted
[~question]: https://img.shields.io/badge/-question-aa66cc.svg
[question]: /pyGSTio/pyGSTi/labels/question
[~wontfix]: https://img.shields.io/badge/-wontfix-ccc.svg
[wontfix]: /pyGSTio/pyGSTi/labels/wontfix
