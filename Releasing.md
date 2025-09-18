<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Get latest sources:](#get-latest-sources)
- [Change version in trepan/version.py:](#change-version-in-trepanversionpy)
- [Update ChangeLog:](#update-changelog)
- [Update NEWS.md from ChangeLog:](#update-newsmd-from-changelog)
- [Check package from github](#check-package-from-github)
- [Make sure pyenv is running and check versions](#make-sure-pyenv-is-running-and-check-versions)
- [Switch to python-3.2, sync that up](#switch-to-python-32-sync-that-up)
- [Make packages](#make-packages)
- [Check packages](#check-packages)
- [Release on github](#release-on-github)
- [Get on PyPI](#get-on-pypi)
- [Push and Pull tags:](#push-and-pull-tags)
- [Move dist files to uploaded](#move-dist-files-to-uploaded)
- [Bump version do dev](#bump-version-do-dev)

<!-- markdown-toc end -->
# Get the latest sources:

    $ git pull

# Change version in trepan/version.py:

    $ emacs trepan/version.py
    $ source trepan/version.py
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .

# Update ChangeLog:

    $ make ChangeLog
    $ codespell ChangeLog

#  Update NEWS.md from ChangeLog:

    $ make check
    $ git commit --amend .
    $ git push origin HEAD # get CI testing going early

# Make sure pyenv is running and check versions

    $ admin-tools/check-newest-versions.sh

# Python 3.11

    $ ./admin-tools/merge-for-3.11.sh
    $ git commit && git commit .
    $ make check
    $ ./admin-tools/check-3.11-versions.sh
    $ git push origin HEAD

# Python 3.6 to 3.10

    $ ./admin-tools/merge-for-3.6.sh
    $ git commit && git commit .
    $ make check
    $ ./admin-tools/check-3.6-3.10-versions.sh
    $ git push origin HEAD

# Python 3.3 to 3.5

    $ ./admin-tools/merge-for-3.3.sh
    $ make check
    $ ./admin-tools/check-3.3-3.5-versions.sh
    $ git push origin HEAD

# Python 3.0 to 3.2

    $ ./admin-tools/merge-for-3.0.sh
    $ make check
    $ admin-tools/check-3.0-3.2-versions.sh
    $ git push origin HEAD

# Check package from GitHub

Todo: turn this into a script in `admin-tools`

	$ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
	$ pyenv local 3.12.6  # or some other non-current version
	$ pip install -e git+https://github.com/rocky/python3-trepan.git#egg=trepan3k
	$ trepan3k --version
	$ trepan3k trepan3k
	$ pip uninstall trepan3k
	$ popd

# Make packages and install locally

    $ ./admin-tools/make-dist-3.0-3.2.sh
    $ (cd dist && pip install *tarball* )
    $ ./admin-tools/make-dist-3.3-3.5.sh
    $ (cd dist && pip install *tarball* )
    $ ./admin-tools/make-dist-3.6-3.10.sh
    $ (cd dist && pip install *tarball* )
    $ ./admin-tools/make-dist-3.11.sh
    $ (cd dist && pip install *tarball* )
    $ ./admin-tools/make-dist-newest.sh
    $ (cd dist && pip install *tarball* )

# Check packages

	$ twine check dist/trepan3k-$__version__*

# Release on github

Goto https://github.com/rocky/python3-trepan/releases/new

Set version, copy in `NEWS.md` item, upload binaries.

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

	$ git pull # to pull down the new tag
	$ pushd /tmp/gittest
	$ pip install -e git+https://github.com/rocky/python3-trepan.git@${__version__}#egg=trepan3k
	$ trepan3k --version
	$ trepan3k trepan3k
	$ pip uninstall trepan3k
	$ popd

# Get on PyPI

	$ twine upload dist/trepan3k-${__version__}*.{whl,gz}

Check on https://pypi.org/project/trepan3k/

# Push and Pull tags:

    $ git pull --tags

# Move dist files to the``uploaded`` directory

	$ mv -v dist/trepan3k-${__version__}* dist/uploaded

# Bump version to dev

In `trepan/version.py`, bump number and add `.dev0`.
