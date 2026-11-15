# Releasing

GitHub Pages can serve the game because it is a static site. There is no game server or account system to run. Saves stay in the player's browser.

The site currently needs about 75 MB, well below GitHub Pages' 1 GB site limit. Its bandwidth is still worth watching if the game becomes popular. GitHub documents a soft limit of 100 GB per month in its [Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits).

## Before uploading the repository

The pre-release scan found no credential patterns in tracked text files or the 18 existing commits. It also found no personal home-directory paths in tracked text. This was a targeted scan, not a guarantee that no sensitive information can exist.

The original installation, `.re`, `dist` and `node_modules` are ignored and were not found in the tracked history. Keep them that way. The `.re` directory includes executable dumps, local analysis output, screenshots and temporary checks. Environment files are ignored, with `.env.example` available for a deliberately shareable template.

The tracked `.claude/launch.json` contains a generic local Vite launch command. It is optional development configuration and contains no credentials. The reverse-engineering helper sources under `tools/re` are also separate from the private executable dumps.

The unresolved publication issue is the original content. `public/assets` contains the original game's converted artwork, audio, levels and fonts. No redistribution permission for that content was found in this checkout. The remake's MIT license does not provide that permission.

The fonts deserve particular attention. `tahoma.ttf` contains Microsoft copyright metadata. The file named `zepplin.ttf` identifies itself as Monotype Corsiva and includes a restriction on copying and distribution. Using a font bundled with a game is not evidence that it can be hosted as a downloadable web font. Microsoft's [font redistribution FAQ](https://learn.microsoft.com/en-us/typography/fonts/font-faq) explains the distinction between referring to an installed font and redistributing its file.

Resolve permission for the original resources, or replace them with resources cleared for distribution, before uploading them publicly. Renaming or converting a file does not establish permission. If files are removed before publication, remember that they already exist in Git history. Deleting them in a later commit or adding an ignore rule does not remove those earlier copies.

The deployment workflow builds the content currently in the repository. It does not remove or license these resources for you.

## Versions

The remake has its own release numbers. A tag such as `v0.1.0` produces a title-screen label of `Remake v0.1.0`. A separate `Original v1.40` label identifies the Windows version used as the reference.

Tags control the published version. The workflow also accepts prerelease tags such as `v0.2.0-beta.1`. Invalid version tags fail the build instead of publishing an arbitrary label.

Local builds without `RELEASE_TAG` use the version in `package.json` followed by `-dev`. Updating that field is useful when starting the next development cycle, but it is not required to stamp a tagged release. Neither version label changes the save format.

Use patch releases for small fixes, minor releases for additions and reserve a first `v1.0.0` for a version you consider ready after normal playtesting. There is no need to copy the original game's release numbering.

## Setting up GitHub Pages

After the publication checks are resolved:

1. Create the GitHub repository and push the project, including `.github/workflows/pages.yml`, to its default branch.
2. In Settings, open Pages and choose GitHub Actions as the build and deployment source.
3. Check the `github-pages` environment under Settings, Environments. If deployment rules restrict it, allow `v*` tags for tag-triggered releases and the default branch for manual runs.
4. Commit the version you want to release, then create and push its tag.

For example:

```sh
git tag -a v0.1.0 -m "First browser release"
git push origin v0.1.0
```

Run those commands after committing and pushing the intended release code. A tag points to a commit, so uncommitted work is not included.

Only pushes of version tags trigger automatic deployment. An ordinary push to the default branch does not update the public game. Publishing a GitHub Release with notes is optional and can use the same tag.

The workflow checks out that exact tag, installs the locked dependencies with Node.js 24, runs the TypeScript checks and production build, then uploads only `dist` to Pages. It uses GitHub's built-in token and does not need a personal access token. The deployment job has Pages write and identity-token permissions. The third-party action references are pinned to commit hashes.

The Pages configuration supplies Vite's base path, so asset URLs work under a repository path such as `/brave-dwarves-2-remake/`. Root sites and custom domains use the path reported by Pages as well. There is no username or repository name hardcoded in the build.

The actual site address appears in the deployment result. Check title-screen versions, audio, both dwarves, saving and loading there before announcing the release. Existing localhost saves will not transfer to that new address.

GitHub's [custom Pages workflow guide](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) and [environment rules](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) explain the hosting setup.

## Manual deployment or rollback

Open Actions, choose Deploy game to GitHub Pages, then Run workflow. Use the default branch for the workflow and enter an existing version tag in the `tag` field. The build still checks out the tag's code, not the branch selected in that form.

This can redeploy the same release or roll back to an older tag that contains the release configuration. It cannot publish untagged work. Do not move an existing release tag to a different commit just to change what is live. Create a new version instead.
