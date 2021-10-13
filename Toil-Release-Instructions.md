1. Create a fresh clone and create branch `releases/1.2.x`:

        git clone https://github.com/Databiosphere/toil.git
        git checkout -b releases/1.2.x
        git push origin releases/1.2.x

1. In a direct edit to master on Github, bump project version from `1.2.0a1` to `1.3.0a1` in `version_template.py`.

1. In a direct commit/push to `releases/1.2.x` bump project version from `1.2.0a1` to `1.2.0` in version_template.py.

1. Build the updated branch from a fresh clone:

        git clone https://github.com/Databiosphere/toil.git
        git checkout releases/1.2.x
        virtualenv --system-site-packages -p python3.6 --never-download venv
        . venv/bin/activate
        make prepare
        make develop extras=[all] (must be the same as the extras in Dockerfile.py)

1.  Once the tests in step 2 finish, tag the HEAD commit on the `releases/1.2.x` branch as `releases/1.2.0` and push that tag:

        git tag -a 'releases/1.2.0' -m 'release 1.2.0'
        git push origin releases/1.2.0

1. On GitHub create a release pointing to this tag. Include release notes giving an overview of bug fixes and new features in this release. Use the number of commits to `master` since the last release to see the changes. Note contributors.

1. CI/CD now takes care of this so this step is unnecessary, but left here as a reminder.

        docker login quay.io
        export TOIL_DOCKER_REGISTRY=quay.io/ucsc_cgl
        export TOIL_DOCKER_NAME=toil
        make push_docker

1. Once the images are created (CI/CD appliance tests conclude), tag the images with `latest` and `1.2.0`: https://quay.io/repository/ucsc_cgl/toil?tab=tags.

1. **PyPI** - **WARNING**: This step cannot be redone!  First make sure that the proper credentials are in `~/.pypirc`, then:

        pip install -U pip setuptools
        pip install setuptools wheel twine --upgrade
        python setup.py egg_info sdist bdist_egg upload
        python setup.py bdist_wheel
        twine upload dist/*whl

1. In a direct edit to the `releases/1.2.x` branch on GitHub, bump project version from `1.2.0` to `1.2.1a1` in `version_template.py`.

1. On http://readthedocs.org/projects/toil/, from admin/versions, set version `1.2.0` to active and build it (click Submit).

1. On http://readthedocs.org/projects/toil/, in admin/advanced, set `1.2.0` to be the default version.

1. In GitHub, go to settings/branches and add `releases/1.2.x` as a protected branch if it is not already.

# Hotfix Release, e.g. `1.2.1`

1. Create a fresh clone and switch to the branch `releases/1.2.x`:

        git clone https://github.com/Databiosphere/toil.git
        git checkout releases/1.2.x

1. Do step #3 above and the following steps, using `1.2.1`, instead of `1.2.0`.
