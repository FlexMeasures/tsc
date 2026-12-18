# Release Management


## Release policy

FlexMeasures is released with [semantic versioning](https://semver.org/).

We strive for a MINOR release roughly once per month,
and to release PATCH versions as soon as issues are fixed.

## Checklist

This checklist guides you through preparing, testing and documenting a release.


### Preparation steps

- [ ] Decide which commits to main you want to include in the release, and make sure the [corresponding milestone](https://github.com/FlexMeasures/flexmeasures/milestones) is up-to-date and 100% complete (move open issues to the next milestone, if needed)
- [ ] Check if the changes which happened justify the next version number you had in mind. https://semver.org/ has a helpful guide to differentiate between MAJOR, MINOR, PATCH releases:
  1. MAJOR version when you make incompatible API changes,
  2. MINOR version when you add functionality in a backwards compatible manner, and
  3. PATCH version when you make backwards compatible bug fixes.


For a PATCH release:

- [ ] Make a new patch release branch for backporting commits with `git branch <major>.<minor>.x` (or check it out if it already exists).
- [ ] Update the patch release branch:
  - [ ] Backport (locally) to our patch release branch all closed PRs that still have the "Still Needs Manual Backport" label: see https://github.com/FlexMeasures/flexmeasures/pulls?q=is%3Apr+label%3A%22Still+Needs+Manual+Backport%22+is%3Aclosed
  - [ ] Prepend each commit message with "Backport PR #xxx: " before pushing
  - [ ] Don't forget to remove the label on the GitHub PRs after backporting
- Continue to testing

For a MINOR or MAJOR release:

- [ ] Write a blog post about the added features in Publii. You can copy an earlier post, but pay attention to metadata on the right (Featured image, Tags, SEO).
- [ ] Be sure to work on main: `git checkout main` and `git pull`
- [ ] Test documentation creation: `uv run poe update-docs`


### Test steps

- [ ] Go to [the QA action page](https://github.com/FlexMeasures/flexmeasures/actions/workflows/docker-qa.yml) and manually request a fresh run. This will run 6 tutorials and the HEMS script via the FlexMeasures client.
- [ ] After ca. 15 minutes, it sgould be green


### Release steps

- [ ] Be sure to work on main: `git checkout main` and `git pull`
- [ ] Update change logs
  - [ ] Insert today's date into `documentation/changelog.rst`
  - [ ] (MINOR or MAJOR) Get the blog post's slug (by copying in Publii, see right side under "SEO") and link to the post from the changelog (copy note from earlier versions).	
  - [ ] Look at `documentation/cli/change_log.rst` to see if we made changes there. Update the date.
  - [ ] Likewise, look at `documentation/api/change_log.rst`
- [ ] Commit & push
  - local changes: `git commit -S -sam "changelog updates for v<major>.<minor>"`
  - `git push`
  - (PATCH) `git checkout` the patch release branch, backport the change log updates, and `git push` again
  - Add the version tag: `git tag -s -a v<major>.<minor>.<patch> -m ""` NOTE: For pre-release images, append "rcX" (e.g. X=1)
  - `git push --tags`
- [ ] Create [a release on GitHub](https://github.com/FlexMeasures/flexmeasures/releases) based on the new tag
  - [ ] You can copy the title from your blog post and also paste the change log notes in there; the "Generate release notes" button is also cool; code assets are added automatically)
  - [ ] NOTE: You can also create a release-candidate this way, select “Set as a pre-release.” Then, the Docker image will not be labelled ``latest`` and GitHub also marks it appropriately.
  - [ ] Check your [GitHub notifications](https://github.com/notifications) or emails for an approval request to release to PyPI (or ask one of the maintainers of the `pypi` environment of the FlexMeasures repository on GitHub). Approve the deployment.
  - [ ] You can follow the release process at [GitHub Actions](https://github.com/FlexMeasures/flexmeasures/actions)
  - [ ] Check whether the new release made it to [PyPI](https://pypi.org/p/flexmeasures)  (this one does its own run of the QA workflow, so it takes a while)
  - [ ] Check whether the new release made it to [DockerHub](https://hub.docker.com/r/lfenergy/flexmeasures/tags). If you did not check "Pre-release", the `latest` image should also be updated. If Docker publication needs to be retried (or you do not yet want an official GH and Pypi release), manually run the “Publish Docker image” workflow with the existing Git tag. Select “Also push as latest” only when retrying a stable release.
  - [ ] Check if the documentation builds on [readthedocs.org](https://readthedocs.org/projects/flexmeasures/builds/) (login via Github)
- [ ] (MINOR or MAJOR) Publish the blog post in Publii ("Sync your website") - if you need a Github token, you can generate one [like this](https://github.com/settings/tokens/new?scopes=public_repo,repo_deployment&description=Token%20for%20Deployment%20to%20GitHub%20Pages). Other Server settings for [Publii under Github Pages](https://getpublii.com/docs/host-static-website-github-pages.html): "Website URL":"flexmeasures.io", "API Server": "api.github.com", "Username": "FlexMeasures", "Repository": "website".
- [ ] Test PyPI release
  - The GitHub release 
  - Test (in some fresh context) if pip installs the fresh version:
    - `python3.14 -m venv testing-fm-latest; source testing-fm-latest/bin/activate`  # make sure this uses a supported Python
    - `pip install --upgrade flexmeasures`  # should download & install new version
    - `python -c "from flexmeasures import __version__; print(__version__)"` # should print your new version
    - `deactivate && rm -rf testing-fm-latest`
- [ ] Mention the release (with link to the blog post) on:
  - [ ] the @flexmeasures@fosstodon.org Mastodon account
  - [ ] the FlexMeasures mailing list
  - [ ] the #flexmeasures channel on LF Energy Slack
  - [ ] other suitable social media accounts of yours
- [ ] (MINOR or MAJOR) Prepare structure for next release cycle
  - [ ] Make an empty commit on main with `git commit --allow-empty -S -sm "Start v<major>.<minor+1>.0"` (MINOR) or `git commit --allow-empty -S -sm "Start v<major+1>.0.0"` (MAJOR)
  - [ ] `git push`
  - [ ] Tag the new commit with `git tag v<major>.<minor+1>.0.dev0` (MINOR) or `git tag v<major+1>.0.0.dev0` (MAJOR)
  - [ ] `git push --tags`
- [ ] Close the current milestone and make a new milestone on https://github.com/FlexMeasures/flexmeasures/milestones (you can move over not-closed issues manually)
- [ ] (MINOR or MAJOR) Update `documentation/changelog.rst` to avoid wasting time on change log merge conflicts later:
  - Add a placeholder for the next patch release
  - Add a placeholder for the next minor release
  - Commit the placeholder(s)
- [ ] (MINOR or MAJOR) Upgrade dependencies now, so they are well-tested when the next version is released. This should be done in a PR to discuss. This way, we spend the most time with newer versions before the next release (so issues are likely to bubble up). Certainly if `uv run poe test` is not successful, we have more work right away.  Also, this is a good moment to try removing conflict-related version limits (see pyproject.toml) 
  - [ ] `git checkout -b chore/upgrade-dependencies-for-v<major>.<minor+1>`  # this branch will be the basis for the PR
  - [ ] `uv lock --upgrade`
  - [ ] `uv sync --group dev --group test`
  - [ ] `git diff | vim -`  # manually inspect which version jumps are major (with uv.lock, there needs to be a good way to do this ... right now it's difficult), mention in PR
  - [ ] `uv run poe test` or `uv run pytest -x`  # if this goes well, we can rather quickly merge the PR, if it fails, we have work to do
  - [ ] Create PR. Mention larger version jumps, removed version limits and observed test failures. Tag the PR with `dependency-hygiene`, so we have a papertrail of us doing this regularly.

