topics:
branching and branch naming
issues
tox testing
travis
test tags: quick, (none), net
vcr
docker



_**Contributions of bug reports, code patches, and documentation are welcome! Thank you in advance!**_

This page describes conventions used by most biocommons projects to standardize package development and deployment. 

# The aspiration

All biocommons projects have these general aspirations:

* python 2.7 and 3.5 supported for all packages (currently, all packages are in Python)
* all packages have substantial unit tests, for both Python versions
* package version is determined solely by repo tag, automatically
* standard development and deployment operations are fully automated
* ci testing (currently at travis-ci), with deployment to pypi automatically on successful testing
* docs at readthedocs

Some biocommons projects do not yet meet these aspriations (particularly the hgvs pacakge), but will attain them shortly.


# Developer quick start

```
git clone git@github.com:biocommons/package.git
cd package
make devready
source venv/bin/activate
# (code away)
make test
# (more coding)
make tox
git commit -a -m "closes #123: fix documentation bug"
```

You will now have a virtual environment (`./venv`) with prerequisites installed.  You may begin coding immediately.






# Makefile Commands


$ make
BASIC USAGE
  help -- display this help message
SETUP, INSTALLATION, PACKAGING
  venv: make a Python 3 virtual environment
  setup: setup/upgrade packages *in current environment*
  devready: create venv, install prerequisites, install pkg in develop mode
  develop: install package in develop mode
  install: install package
  bdist bdist_egg bdist_wheel build sdist: distribution options
  upload: upload to pypi
  upload_*: upload to named pypi service (requires config in ~/.pypirc)
TESTING
  test: execute tests
  tox: execute tests via tox
UTILITY TARGETS
  reformat: reformat code with yapf and commit
  docs -- make sphinx docs
  clean: remove temporary and backup files
  cleaner: remove files and directories that are easily rebuilt
  cleaner: remove files and directories that require more time/network fetches to rebuild



Development occurs in the default branch. Please work in feature branches or bookmarks from the default branch. Feature branches should be named for the eutils issue they fix, as in 121-update-xml-facades. When merging, use a commit message like "closes #121: update xml facades to new-style interface". ("closes #n" is recognized automatically and closes the ticket upon pushing.)

The included Makefile automates many tasks. In particular, make develop prepares a development environment and make test runs unittests. (Please run tests before committing!)

Again, thanks for your contributions.