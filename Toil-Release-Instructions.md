**Note:** If your Toil GitHub repository remote is named something other than `origin` (e.g., `upstream`), substitute that remote name in all the commands below.

1. Figure out what version number the release will be (here, `1.2.x`). Consult the [[Draft Changelog]], and bump the major version for breaking changes.

1. Update the AWS instance typed by running:
   ```
   src/toil/utils/toilUpdateEC2Instances.py
   ```
   Commit the result and create a pull request (PR) to master.
   
   Wait for:
   - CI to pass (check GitLab CI status at https://gitlab.com/ucsc_cgl/toil/-/pipelines)
   - Code review approval
   - The PR to be merged to master
   
   This step is a prerequisite that must complete before creating the release branch.

1. Create branch `releases/1.2.x` based on the updated instances commit:

        git checkout -b releases/1.2.x

1. Notify people such as https://matrix.to/#/@mr-c:matrix.org about the impending release.

1. In a direct commit/push to `master`, [bump project version from `1.2.0a1` to `1.3.0a1` in `version_template.py`](https://github.com/DataBiosphere/toil/edit/master/version_template.py).

1. In a direct commit to `releases/1.2.x`, bump project version from `1.2.0a1` to `1.2.0` in `version_template.py`, and push.

        git add version_template.py
        git commit
        git push origin releases/1.2.x

1. Build the updated branch *with a clean build*, to make sure `src/toil/version.py` is correct.

        git checkout releases/1.2.x
        virtualenv --system-site-packages -p python3.10 --never-download venv
        # Or: python3.10 -m venv venv
        . venv/bin/activate
        # make clean wants sphinx-build first
        make prepare
        make clean
        make develop extras='[all]'  # (must be the same as the extras in Dockerfile.py)
    **TODO**: Should there be a test step here???

1.  Once the tests from step 5 finish, tag the HEAD commit on the `releases/1.2.x` branch as `releases/1.2.0` and push that tag:

        git tag -a 'releases/1.2.0' -m 'release 1.2.0'
        git push origin releases/1.2.0

1. On GitHub create a release pointing to this tag. Include release notes giving an overview of bug fixes and new features in this release. Use the [[Draft Changelog]], or the diff linked from the number of commits to `master` since the last release, to see the changes. Note contributors.

1. CI/CD will create and upload the appliance images to quay.io.  This used to be done manually with `make push_docker`.

1. Once the images are created (CI/CD appliance tests conclude), tag the images with `latest` and `1.2.0`: https://quay.io/repository/ucsc_cgl/toil?tab=tags. Assign the tags to the build for the latest Python release. Since the image is multi-architecture, this can't be done with `docker tag`; you need to use a tool like [`regctl`](https://github.com/regclient/regclient/):
```
regctl image copy quay.io/ucsc_cgl/toil:8.1.0b1-4bb05349c027096ab4785259e39b2648118b5dd7-py3.13 quay.io/ucsc_cgl/toil:8.1.0b1
regctl image copy quay.io/ucsc_cgl/toil:8.1.0b1-4bb05349c027096ab4785259e39b2648118b5dd7-py3.13 quay.io/ucsc_cgl/toil:latest
```

1. Verify no untracked files will be included in the release.
    
    Before building the PyPI packages, check the source and documentation directories for untracked files:
    
    ```
    git status src/ docs/
    ```
    
    If untracked files are listed, either delete them (if they're development artifacts) or use a fresh clone to ensure nothing unexpected gets packaged.

1. Build the packages for PyPI.

        make clean
        pip install --upgrade pip
        pip install --upgrade setuptools wheel build
        python -m build

1. Double-check to make sure you aren't including files to the release that shouldn't go there, like one-off development files left lying around. If in doubt, use a fresh clone to do the build (for `version.py`) and package build!

1. **PyPI** - **WARNING**: This step cannot be redone!  First make sure that the proper credentials are in `~/.pypirc`, then:

        pip install --upgrade twine 'packaging>=24.2'
        twine upload dist/*

1. In a direct edit to the `releases/1.2.x` branch on GitHub, bump project version from `1.2.0` to `1.2.1a1` in `version_template.py`.

1. On http://readthedocs.org/projects/toil/, check to make sure that the latest docs built correctly.

# Hotfix Release, e.g. `1.2.1`

1. Create a fresh clone and switch to the branch `releases/1.2.x`:

        git clone https://github.com/Databiosphere/toil.git
        git checkout releases/1.2.x

1. Do step #3 above and the following steps, using `1.2.1`, instead of `1.2.0`.
