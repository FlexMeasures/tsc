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
- Work on a fresh copy of the repo:
  - [ ] `git clone git@github.com:FlexMeasures/flexmeasures.git flexmeasures-release`
  - [ ] `cd flexmeasures`
  - [ ] `uv sync --group dev --group test`
- Be sure you only work on FlexMeasures core. The `FLEXMEASURES_PLUGINS` setting should not be set.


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

- [ ] Run automated tests via `uv run poe test`.
- [ ] Create the docker compose stack (this tests building and also creates the Docker image for release):
  - `docker rm flexmeasures-release-server-1 flexmeasures-release-worker-1; docker rmi flexmeasures-release-server flexmeasures-release-worker`  (might need a `docker compose down` if you've built earlier)
  - `docker compose build`  (Is the `docker-compose-data` dir posing a permission problem? Delete it first with `sudo rm -rf docker-compose-data`.)

For a MINOR or MAJOR release:

- [ ] Run a quick QA to see problems not covered by tests: We'll bring up [our docker compose stack](https://flexmeasures.readthedocs.io/en/latest/dev/docker-compose.html#seeing-it-work-running-the-toy-tutorial) for this:
  - [ ] Make sure first that `LOGGING_LEVEL` is not "DEBUG", but higher (the worker can time out otherwise)
  - [ ] `docker compose up`  # already makes a toy account in container
  - [ ] Run the tutorials and check for errors, occasionally look at the graphs and compare to the ones in the docs:
    - [ ] `./documentation/tut/scripts/run-tutorial-in-docker.sh`  (should create a schedule)
    - [ ] `./documentation/tut/scripts/run-tutorial2-in-docker.sh`  (also a schedule)
    - [ ] `./documentation/tut/scripts/run-tutorial3-in-docker.sh`  (two schedules, the 2nd PV & battery)
    - [ ] `./documentation/tut/scripts/run-tutorial4-in-docker.sh`  (process schedules, but are not shown)
    - [ ] `./documentation/tut/scripts/run-tutorial5-in-docker.sh`  (multiple reports)
    - Note 1: If midnight goes by between `docker compose up` and a live test like the tutorials, the data might be not what tests expect anymore. 
    - Note 2: If you repeat the tutorials, you may need to re-create the toy account. For that, you might need to `rm /usr/var/flexmeasures-instance/.toy-account-created` in the server container.
  - [ ] (MAJOR release) Also check with `--as-job`, as that touches different code:
    - `TOMORROW=$(date --date="next day" '+%Y-%m-%d'); docker exec -it flexmeasures-release-worker-1 bash -c "flexmeasures add schedule --sensor 2 --flex-context '{\"consumption-price\": {\"sensor\": 1}}' --start ${TOMORROW}T07:00+01:00 --duration PT12H --soc-at-start 50% --flex-model '{\"soc-min\": \"225 kWh\"}' --as-job"`  # the output should tell you that a job was added to the queue
    - `docker logs flexmeasures-release-worker-1`  # this should tell you if schedule creation went well, e.g. "Job 0b0bf442-799b-47e0-b6d7-6ac1b732bde9 made schedule"
  - [ ] Do a quick UI test: log in toy-user, select "toy-building" asset, view Graphs page (select Today and Tomorrow in date picker ― you should see the schedule).
    - The cleanest approach is to do this in a new incognito/private browser window. Hit F12 and check in the dev console if there are errors in the Network & Console tabs.
  - [ ] Finally, run the HEMS script via the client (testing much of the FlexMeasures API as well):
    - [ ] Go to your flexmeasures-client repo (or clone one) and go to the `HEMS` dir: `cd examples/HEMS`.
    - [ ] Edit the HEMS config at `const.py`. Make sure username and password are set to the toy user credentials ("toy-user@flexmeasures.io", "toy-password")
    - [ ] Browse the results at `http://localhost:5000/` -> "My Account" -> search for the "MY Building" asset -> vie the "Graphs" page. There should be schedules around 15 Jan 2030, as well as daily KPIs.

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
  - Add the version tag: `git tag -s -a v<major>.<minor>.<patch> -m ""`
  - `git push --tags`
- [ ] Create [a release on GitHub](https://github.com/FlexMeasures/flexmeasures/releases) based on the new tag (you can copy the title from your blog post and also paste the change log notes in there; the "Generate release notes" button is also cool; code assets are added automatically)
- [ ] [GitHub Actions](https://github.com/FlexMeasures/flexmeasures/actions)
  - [ ] Check your [GitHub notifications](https://github.com/notifications) or emails for an approval request to release to PyPI (or ask one of the maintainers of the `pypi` environment of the FlexMeasures repository on GitHub). Approve the deployment.
  - [ ] Check whether the new release made it to [PyPI](https://pypi.org/p/flexmeasures)
  - [ ] Check if the documentation builds on [readthedocs.org](https://readthedocs.org/projects/flexmeasures/builds/) (login via Github)
- [ ] (MINOR or MAJOR) Publish the blog post in Publii ("Sync your website") - if you need a Github token, you can generate one [like this](https://github.com/settings/tokens/new?scopes=public_repo,repo_deployment&description=Token%20for%20Deployment%20to%20GitHub%20Pages). Other Server settings for [Publii under Github Pages](https://getpublii.com/docs/host-static-website-github-pages.html): "Website URL":"flexmeasures.io", "API Server": "api.github.com", "Username": "FlexMeasures", "Repository": "website".
- [ ] Test PyPI release
  - Test (in some fresh context) if pip installs the fresh version:
    - `python3 -m venv testing-fm-latest; source testing-fm-latest/bin/activate`
    - `pip install --upgrade flexmeasures`  # should download & install new version
    - `python -c "from flexmeasures import __version__; print(__version__)"` # should print your new version
    - `deactivate && rm -rf testing-fm-latest`
- [ ] Release to Docker Hub:
  - [ ] In the `flexmeasures-release` folder, checkout the right tag: `git checkout v<major>.<minor>.<patch>`
  - [ ] Re-build, because we want the new git version tag to be part of it: `docker compose build`
  - [ ] `docker tag flexmeasures-release-server:latest lfenergy/flexmeasures:v<major>.<minor>.<patch>`
  - [ ] `docker tag flexmeasures-release-server:latest lfenergy/flexmeasures:latest`
  - [ ] `docker login -u flexmeasures`  # Credentials for the Docker account are in Seita's keepass store. When using Docker Desktop (maybe for all Docker demons), you need a GPG key to use the Linux pass-store (https://docs.docker.com/desktop/get-started/#sign-in-to-docker-desktop)
  - `docker push lfenergy/flexmeasures:v<major>.<minor>.<patch>`
  - `docker push lfenergy/flexmeasures:latest`
  - Check on https://hub.docker.com/r/lfenergy/flexmeasures/tags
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

