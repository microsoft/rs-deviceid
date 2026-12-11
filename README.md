# Device ID for Rust

`deviceid` provides a device ID for a given system, based on the `DevDeviceId` specification.

## Contributing

This project welcomes contributions and suggestions.  Most contributions require you to agree to a
Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us
the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide
a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions
provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or
contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Releasing

Releases are automated with [release-plz](https://release-plz.dev) in
`.github/workflows/release-plz.yml`. The workflow uses no stored secrets: it uses the automatic
`GITHUB_TOKEN` for repository operations and
[crates.io Trusted Publishing](https://crates.io/docs/trusted-publishing) (GitHub OIDC) to publish.

To release:

1. On pushes to `main`, release-plz checks for changes to release. When it finds changes, it
   force-pushes the `release/next` branch with the version bump and the `CHANGELOG.md` update,
   and starts CI on that branch. When there is nothing to release, it deletes `release/next`.
2. A maintainer opens a PR from `release/next` to `main` (the workflow run summary has a link),
   and can edit the version or changelog on that branch.
3. Another maintainer approves the release PR, and it is merged.
4. After the merge, the workflow finds that the new version has no `vX.Y.Z` tag. It runs CI
   (`rust.yml`) on the merge commit, and when CI succeeds it starts the release job. That job waits
   for approval of the `release` environment. A required reviewer approves the deployment. The job
   then publishes to crates.io, pushes the tag, and creates the GitHub release. Pushes with an
   already-tagged version do not request approval.

   If CI fails, the release job is skipped and no approval is requested. If the failure was
   transient, re-run the failed jobs of the *Release-plz* run. If it needs a code fix, merge the
   fix; that push starts a new *Release-plz* run for the new commit.

**Updating an open release PR.** Each push to `main` regenerates and force-pushes `release/next`,
then starts CI on it. If a release PR is open, it picks up the new commit, but:

- edits you made on `release/next` are lost; make them again, or merge the release PR before
  other PRs;
- an earlier approval no longer counts, so a maintainer must approve again.

**Pending publish approvals.** Each push to `main` while the version is untagged requests a new
`release` approval. Approve the one from the release PR merge. Reject the others: if one of them
runs first, it publishes from a later commit of `main`. If one runs after the version is published,
release-plz skips it.

To recreate `release/next` without a new push to `main`, re-run the latest *Release-plz* workflow
run on `main` from the Actions tab.

Only maintainers can release: merging requires write access, and publishing requires approval
from a `release` environment reviewer.

The workflow does not open the release PR itself because the `microsoft` organization does not
allow `GITHUB_TOKEN` to create pull requests.

One-time setup (requires repository admin and crates.io owner):

- **GitHub → Settings → Environments:** create `release`, add the maintainers (or a maintainer
  team) as *Required reviewers*, and allow only `main` under *Deployment branches and tags*.
  Leave *Prevent self-review* off so a maintainer can approve a release they started. Turn off
  *Allow administrators to bypass configured protection rules*.
- **crates.io → deviceid → Settings → Trusted Publishing:** add a GitHub publisher with owner
  `microsoft`, repository `rs-deviceid`, workflow `release-plz.yml`, and environment `release`.
- `main` already requires the `build` status check, so the release PR must pass CI before merge.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft 
trademarks or logos is subject to and must follow 
[Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general).
Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship.
Any use of third-party trademarks or logos are subject to those third-party's policies.
