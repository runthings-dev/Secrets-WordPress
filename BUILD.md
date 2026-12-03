# Build Commands

## Fresh Clone Setup

```bash
composer install
```

## After Code Changes

```bash
composer dump-autoload
```

## Release Build

1. `rtp-build --changelog` to copy to clipboard

2. Paste changelog prompt into agent and run

3. Set the release version in:

   - The `Version` plugin header in root file
   - The define or class var in the root file
   - The `Stable tag` in `readme.txt`.

   Leave these version changes uncommitted.

4. `rtp-build`

   **Note:** No npm pipeline. Script runs `composer dump-autoload` automatically.

## Playground release smoke test

After the WordPress.org deployment completes, sign in as a plugin committer and
use **Test Preview** on the plugin page. WordPress.org installs the published
plugin and the Blueprint sets up the three pages and opens the Add Secret form.

To test a specific published ZIP, set `release_zip_url` to its direct download
URL and run this from the plugin root with `jq` and the [Playground CLI prerequisites](https://developer.wordpress.org/playground/developers/local-development/wp-playground-cli/).

```bash
(
  set -e
  release_zip_url='https://github.com/rtpHarry/Secrets-WordPress/releases/download/<tag>/Secrets-WordPress.zip'
  playground_dir=$(mktemp -d "${TMPDIR:-/tmp}/runthings-secrets-playground.XXXXXX")
  trap 'rm -rf "$playground_dir"' EXIT
  jq --arg url "$release_zip_url" '
    .steps |= [{
      step: "installPlugin",
      pluginData: {resource: "url", url: $url},
      options: {activate: true}
    }] + .
  ' .wordpress-org/blueprints/blueprint.json > "$playground_dir/blueprint.json"
  npx @wp-playground/cli@latest server --blueprint="$playground_dir/blueprint.json"
)
```

Create a secret using dummy text, follow the generated viewing link and check
that the same text appears.
