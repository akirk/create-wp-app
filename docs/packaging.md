# Package a WpApp Plugin

[Documentation index](README.md) · [Existing-plugin conversion](migrating-existing-apps.md)

A plugin's source tree and its installable distribution serve different purposes. WpApp needs Composer's autoloader at runtime, even when another active app supplies the selected framework provider.

## Source Branch

Keep application code and `composer.json` in source control. The convention used by Travel App and Cook App excludes generated dependencies and the app's lockfile:

```gitignore
/vendor/
composer.lock
```

Merge [the example ignore rules](examples/plugin.gitignore) with existing project rules. If dependencies are already tracked, stop tracking them while preserving local files:

```bash
git rm -r --cached vendor/
git rm --cached composer.lock
```

Run only the commands for paths that are currently tracked. Do not delete the local vendor directory while developing in an active plugin installation.

Configure a plugin-specific Composer autoloader suffix:

```json
{
    "config": {
        "autoloader-suffix": "myapp"
    }
}
```

Merge this setting into the existing Composer configuration. It complements wp-app's shared-provider handling; it does not select which plugin supplies the active framework.

## Distribution Branch or Release Tree

[The example GitHub Actions workflow](examples/build-dist.yml) follows the sibling apps: pushes to `main` build only `dist/main`, while pull requests receive a Playground preview link assembled from their source commit and the framework dependency. PRs and other branches do not get distribution branches. Production dependencies for `dist/main` are installed with:

```bash
composer install --no-dev --optimize-autoloader --no-interaction --no-scripts --no-plugins
```

The workflow stamps the plugin Version header with the source commit, points the app install steps in `blueprint*.json` and optional `demo.json` at `dist/main`, and force-adds ignored `vendor/` files only in its generated distribution commit. Its GitHub token needs write access to contents for that job. Branch protection must permit that job to update the generated branch. Install from the distribution branch or package its contents, not a ZIP of the source branch.

For a release workflow, build a separate tree from the source archive, install production dependencies there, and package that tree. Honor `.gitattributes` export exclusions, and keep source-only tests, CI files, and development dependencies out of the shipped plugin. Preserve each project's version-stamping and release checks.

Ignoring the lockfile means a later build may resolve a newer compatible framework version. If a project requires reproducible dependency versions, commit its lockfile and retain that policy. Both approaches keep `vendor/` out of the source branch and build it for distribution.

## Pull Request Playground Previews

Copy [build-dist.yml](examples/build-dist.yml) to `.github/workflows/build-dist.yml` and [blueprint.json](examples/blueprint.json) to the app's repository root. Replace `example-owner/my-app` with the repository, and replace `my-app` in the landing page, target folders, file paths, and activation step with the plugin's slug and main file. Keep a standard WordPress Plugin Name and Version header for the distribution version stamp. If the project already has a blueprint, preserve its app-specific setup and dependency steps.

The preview job reads `blueprint.json` from the exact PR head commit. It changes only this repository's `git:directory` install to the PR repository and commit SHA, preserving the steps that assemble dependencies. It embeds the resulting JSON in a Playground link and updates a marked section of the PR description. An optional `demo.json` gets a second link; existing prose and other body sections are preserved. No PR distribution branch is created.

The companion blueprint installs the app without activating it, downloads the **whole wp-app package** into its vendor directory (including assets and Composer metadata), and writes the scaffolder's Composer-lite autoloader before activating the app. It does not copy only `src/` or maintain a hand-written framework class list. The autoloader reads the app and framework Composer `files` and PSR-4 declarations. This example assembles wp-app; apps needing additional Composer packages or unsupported autoload modes need corresponding blueprint steps or a dependency build. Select a framework tag or commit instead of `main` when a preview must use a fixed runtime version.

The workflow uses `pull_request_target` only for the description-update job, which has contents-read and pull-request-write access. That job reads JSON through the GitHub API and constructs links; it does not check out the PR, run Composer, or execute PR-provided code on the runner. The app code runs when a reviewer opens the Playground link. The distribution job is restricted to pushes to `main` and has its own contents-write permission.

The example is a template for an app repository, not a workflow to install in the create-wp-app package itself. For release ZIPs and WordPress.org deployments, continue building production dependencies in a release tree as described above.

## Validate

Validate Composer, build the distribution in CI, and verify that the generated plugin contains `vendor/autoload.php`. Test activation on a disposable WordPress site with other wp-app consumers disabled; then test alongside another app to exercise shared-provider loading. Keep these tests separate from production data.
