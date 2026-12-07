My Addon repo

## Updating open3e

The build workflow checks hourly for the latest open3e release and builds the
matching images. After a successful build, it opens a pull request updating
`open3e/config.yaml`. Merge that pull request to make the new version available
to Home Assistant and create the add-on release. An open version update pull
request prevents repeated scheduled builds of the same version.

In the repository's Actions settings, enable **Allow GitHub Actions to create
and approve pull requests**. Pull requests created with `GITHUB_TOKEN` may
require approval before their Actions workflows run.
