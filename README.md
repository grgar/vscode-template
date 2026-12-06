# VS Code extension template

This is @grgar's template for VS Code extensions.  
It's probably not useful for anyone else (at the moment at least).

The main changes are:

- using tabs, obviously
- adding a Makefile, they're great

## Releasing

Releases run entirely in GitHub Actions ([release.yml](.github/workflows/release.yml)), triggered by pushing a `v*` tag. The release notes are written by hand in GitHub first:

1. Create a GitHub release for the new version's tag (e.g. `v1.2.3`) and save it as a **draft**. Use **Generate release notes** in the form if you like, then edit them. The release body is used as-is as this version's changelog entry. The workflow fails, before publishing anything, if no release (draft or published) exists for the tag, and it never generates notes itself.
2. Start the release, either by:
   - publishing the draft, which makes GitHub create the tag and so triggers the workflow, or
   - leaving it as a draft and pushing the tag: run `make release` locally (computes the next version from `git describe`, tags the current commit, and pushes the tag), or run the **Release** workflow from the Actions tab (does the same remotely on the branch you run it from, an unsigned tag by the github-actions bot). Publish the draft afterwards. The draft's tag must match the tag that gets created.

The workflow then tests, packages, publishes to the Visual Studio Marketplace, and attaches the `.vsix` to the existing release. `CHANGELOG.md` is built at release time from this version's release notes followed by every earlier published release, newest first. It ships only inside the `.vsix`, where the Marketplace renders it as the changelog tab, and is never committed. Likewise the `version` in `package.json` is just a `0.0.0` placeholder: each release is packaged with the version from its tag.

Pull requests are built by [ci.yml](.github/workflows/ci.yml), which runs the tests and uploads a `.vsix` (versioned `x.y.z-pr.<PR>.<run>`) as a workflow artifact. Download it from the run's summary page and install it with `code --install-extension`.

### Publishing credentials

The Visual Studio Marketplace publish uses [trusted publishing](https://developer.microsoft.com/blog/trusted-publishing-visual-studio-marketplace/) (OIDC), so no Marketplace token is stored in the repository. Once per repository, create a policy on the Marketplace [publisher management page](https://marketplace.visualstudio.com/manage) (**Trusted Publishing** tab → **Create**):

- **Repository owner** and **Repository** — this repository's owner and name
- **Workflow** — `release.yml`
- **Environment** — leave empty (the release job doesn't use one)

For a private repository the policy must be used within 48 hours of creating it, or it expires.

The release job keeps credentials away from untrusted code: the checkout doesn't persist the git token, and `GH_TOKEN` and `OVSX_PAT` are set only on the steps that use them, so `npm ci` install scripts, tests and packaging never see them. CI and release use Node 22 with npm 12, which doesn't run dependency install scripts unless approved.

Optional repository secret:

- `OVSX_PAT` — [open-vsx.org](https://open-vsx.org) token; if set, the extension is also published to Open VSX (the namespace must be claimed once first)
