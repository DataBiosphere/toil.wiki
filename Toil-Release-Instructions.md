1. Create a fresh clone and create branch `releases/1.2.x`:

        git clone git@github.com:DataBiosphere/toil.git
        cd toil
        git checkout -b releases/1.2.x

1. In a direct commit/push to `master`, [bump project version from `1.2.0a1` to `1.3.0a1` in `version_template.py`](https://github.com/DataBiosphere/toil/edit/master/version_template.py).

1. In a direct commit to `releases/1.2.x` in your clone, bump project version from `1.2.0a1` to `1.2.0` in `version_template.py`, and push.

        git add version_template.py
        git commit
        git push origin releases/1.2.x

1. In your fresh clone from step 1 (or a new one), build the updated branch. *Don't* use a development repository where a `src/toil/version.py` already exists!

        git clone https://github.com/Databiosphere/toil.git
        cd toil
        git checkout releases/1.2.x
        virtualenv --system-site-packages -p python3.9 --never-download venv
        . venv/bin/activate
        make prepare
        make develop extras=[all]  # (must be the same as the extras in Dockerfile.py)
    **TODO**: Should there be a test step here???

1.  Once the tests in step 2 finish, tag the HEAD commit on the `releases/1.2.x` branch as `releases/1.2.0` and push that tag:

        git tag -a 'releases/1.2.0' -m 'release 1.2.0'
        git push origin releases/1.2.0

1. On GitHub create a release pointing to this tag. Include release notes giving an overview of bug fixes and new features in this release. Use the [[Draft Changelog]], or the diff linked from the number of commits to `master` since the last release, to see the changes. Note contributors.

1. CI/CD will create and upload the appliance images to quay.io.  This used to be done manually with `make push_docker`.

1. Once the images are created (CI/CD appliance tests conclude), tag the images with `latest` and `1.2.0`: https://quay.io/repository/ucsc_cgl/toil?tab=tags. Assign the tags to the build for the latest Python release.

1. **PyPI** - **WARNING**: This step cannot be redone!  First make sure that the proper credentials are in `~/.pypirc`, then:

        rm -rf dist
        pip install pip --upgrade
        pip install setuptools wheel build twine --upgrade
        python setup.py egg_info sdist bdist_egg upload # Note that the upload step now fails!
        python setup.py bdist_wheel
        twine upload dist/*
    **TODO**: We should come up with a command set that doesn't invoke setup.py, because setup.py upload now always fails, because PyPI wants us to switch to a different, standalone uploader. https://blog.ganssle.io/articles/2021/10/setup-py-deprecated.html has a table with new recipes.

1. In a direct edit to the `releases/1.2.x` branch on GitHub, bump project version from `1.2.0` to `1.2.1a1` in `version_template.py`.

1. On http://readthedocs.org/projects/toil/, check to make sure that the latest docs built correctly.

# Hotfix Release, e.g. `1.2.1`

1. Create a fresh clone and switch to the branch `releases/1.2.x`:

        git clone https://github.com/Databiosphere/toil.git
        git checkout releases/1.2.x

1. Do step #3 above and the following steps, using `1.2.1`, instead of `1.2.0`.
