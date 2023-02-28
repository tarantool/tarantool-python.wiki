# How to make a release

Since 0.10.0 ([PR #248](https://github.com/tarantool/tarantool-python/pull/248)) the publishing is automatic (see [packing action](https://github.com/tarantool/tarantool-python/actions/workflows/packing.yml)), so there is just a couple of things have left that you should do manually.

* Change `Unreleased` to new version in `CHANGELOG.md` (example: [PR #258](https://github.com/tarantool/tarantool-python/pull/258)).
* Write release notes into `debian/changelog` file (example: [PR #258](https://github.com/tarantool/tarantool-python/pull/258)).
* Merge these changes to the master branch.
* Create and push an annotated tag: `git tag -a --cleanup verbatim X.Y.Z` and place release notes into the tag annotation.
* Wait until the [packing action](https://github.com/tarantool/tarantool-python/actions/workflows/packing.yml) succeeds.
* Create [GitHub release](https://github.com/tarantool/tarantool-python/releases) from the tag.
* Share the news in the [community](https://t.me/tarantoolru) and team chats!

The guide below was used for manual deploy before 0.10.0. There are many useful tips there, so I leave it as is, just don't treat it as step-by-step guide for latest versions release.

# How to make a release (old)

* Write release notes based on unreleased changes in `CHANGELOG.md`.
  * Suggested sections are 'Overview', 'Breaking changes', 'New features', 'Bugfixes', 'Other'.
  * Features and bugfixes are about what a user can feel. Move code health activities such as improving testing or CI into its own section or 'Other' section.
  * Follow our [style recommendations](https://www.tarantool.io/en/doc/latest/contributing/release_notes/).
  * Ask a teammate to take a second glance.
* Open a pull request with the version update.
  * Bump version in `CHANGELOG.md`. Add a new 'Unreleased' section.
  * Add an entry into `debian/changelog` file.
  * Change `Version` field in `rpm/tarantool-python.spec` file.
  * Change `__version__` variable in `tarantool/__init__.py` file.
* Build, upload to **test.pypi.org**, verify.
  * Register on https://test.pypi.org/account/register/ to proceed with the next steps.
  * Invoke `python setup.py sdist` to create `dist/tarantool-X.Y.Z.tar.gz`.
  * Install `wheel` package for Python.
  * Invoke `python setup.py bdist_wheel` to create `dist/tarantool-X.Y.Z-py3-none-any.whl`.
  * Verify it: `twine check dist/*`.
  * Perform a test upload and verify it:

    ```shell
    $ twine upload -r testpypi dist/*
    $ virtualenv -p python3.10 ~/.env-3.10-test-tarantool-python
    $ . ~/.env-3.10-test-tarantool-python/bin/activate
    $ pip install --index-url https://test.pypi.org/simple tarantool
    $ tarantool foo.lua
    $ python
    >>> import tarantool
    >>> <..test something..>
    ```
* Get the pull request merged. Pull the fresh `master`.
* Tag a release on GitHub.
  * Create an annotated tag: `git tag -a --cleanup verbatim X.Y.Z`. Place release notes into the tag annotation.
  * Push the tag: `git push --tags`.
* Create a release on GitHub: https://github.com/tarantool/tarantool-python/releases.
* Build and upload the release to PyPI.
  * Register on https://pypi.org/account/register/ to proceed with the next steps.
  * Clean everything in the repository just in case: `git clean -xffd`.
  * Invoke `python setup.py sdist` to create `dist/tarantool-X.Y.Z.tar.gz`.
  * Invoke `python setup.py bdist_wheel` to create `dist/tarantool-X.Y.Z-py3-none-any.whl`.
  * Verify it: `twine check dist/*`.
  * Upload to PyPI: `twine upload dist/*`.
* Verify the release:

  ```shell
  $ cd $(mktemp -d)
  $ tarantool -e "box.cfg{listen = 3301} box.schema.user.grant('guest', 'super')" -i
  ```

  ```shell
  $ virtualenv -p python3.10 ~/.env-3.10-test-tarantool-python-release
  $ . ~/.env-3.10-test-tarantool-python-release/bin/activate
  $ pip install tarantool
  <..is the fresh version installed?..>
  $ python
  >>> import tarantool
  >>> c = tarantool.connect('localhost', 3301)
  >>> c.call('box.info')
  ```