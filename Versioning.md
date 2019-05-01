# pyGSTi Version Numbers

_The standards on this page are a proposal and may not apply to the current
version of pyGSTi_

pyGSTi uses a modified semantic versioning numbering
system. [Releases][releases] are numbered like this:

<p align="center"><code>v[official].[major].[minor].[patch]</code></p>

Where:

- The `official` version is either **0** for a _development_ release, or **1**
  for a _production_ release.

- The `major` version is incremented when a release makes _incompatible API
  changes._

- The `minor` version is incremented when a release adds _new functionality
  without breaking backwards-compatibility._

- The `patch` version is incremented when a release only includes
  _backwards-compatible bug fixes._

The only place where the version number is defined is in the git tag of a new
release. pyGSTi uses [setuptools-scm][setuptools-scm] internally to determine
the current version number. On an unstable development version of pyGSTi, the
current version number looks like this:

<p align="center"><code>[next_version].dev[distance]+g[revision]</code></p>

Where:

- The `next_version` is determined by adding 1 to the last version number of the
  latest tag from the current commit.

- The `distance` is the number of commits since the latest tag.

- The `revision` is the abbreviated git slug of the latest commit.

You can check the installed version of pyGSTi like this:

```console
$ python -c "import pygsti; print(pygsti.__version__)" 2>/dev/null ⏎
0.9.7.4.dev105+g844d62ec
```

You should use the above command whenever you want to reference the
currently-installed version number of pyGSTi in a script.

[releases]: /pyGSTio/pyGSTi/releases

[setuptools-scm]: https://pypi.org/project/setuptools-scm/
