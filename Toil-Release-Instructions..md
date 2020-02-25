1. Create a fresh clone and create branch `releases/1.2.x`.
   1. `git clone https://github.com/Databiosphere/toil.git`
   2. `git checkout -b releases/1.2.x`
   2. `git push origin releases/1.2.x`
2. In a direct edit to master on Github, bump project version from `1.2.0a1` to `1.3.0a1` in version_template.py.
3. In a direct commit/push to `releases/1.2.x` bump project version from `1.2.0a1` to `1.2.0` in version_template.py.
4. Build the updated branch from a fresh clone.
   1. `git clone https://github.com/BD2KGenomics/toil.git`
   2. `git checkout releases/1.2.x`
   3. `virtualenv --system-site-packages -p python3.6 --never-download venv`
   4. `. venv/bin/activate`
   5. `make prepare`
   6. `make develop extras=[all]` (must be the same as the extras in `Dockerfile.py`)
5. Once the tests in step 2 finish, tag the `HEAD` commit on the `releases/1.2.x` branch as `releases/1.2.0` and push that tag.
   1. `git tag -a 'releases/1.2.0' -m 'release 1.2.0'`
   2. `git push origin releases/1.2.0`
   3. On GitHub create a release pointing to this tag. Include release notes giving an overview of bug fixes and new features in this release. Use the number of commits to master since the last release to see the changes. Note contributors.
6. Push Docker.
    1. `docker login quay.io`
    2. `export TOIL_DOCKER_REGISTRY=quay.io/ucsc_cgl`
    3. `export TOIL_DOCKER_NAME=toil`
    4. make push_docker
    5. Tag that image with `latest` and `1.2.0` on Quay.io.
7. PyPI (**WARNING: This step cannot be redone.)
    1. Make sure that the proper credentials are in ~/.pypirc.
    2. `pip install setuptools --upgrade`
    3. `python setup.py egg_info sdist bdist_egg upload`
    4. `pip install wheel twine`
    5. `python setup.py bdist_wheel`
    6. `twine upload dist/*whl`
8. In a direct edit to the `releases/1.2.x` branch on GitHub, bump project version from `1.2.0` to `1.2.1a1` in `version_template.py`.
9. On http://readthedocs.org/projects/toil/:
    1. From admin/versions, set version `1.2.0` to active and build it (click `Submit`).
    2. In admin/advanced, set `1.2.0` to be the default version.


# Hotfix release, e.g. `1.2.1`

0. PR the necessary changes to the 1.2.x branch, and test it.
1. Create a fresh clone and switch to the branch `releases/1.2.x`.
   1. `git clone https://github.com/Databiosphere/toil.git`
   2. `git checkout releases/1.2.x`
2. Do step #3 above and the following steps, using 1.2.1, instead of 1.2.0.
