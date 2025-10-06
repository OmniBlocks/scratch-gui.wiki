## Issue #154 — Dynamic app version not reflected in UI

- **Status:** Resolved
- **Date:** 2025-10-06
- **Affected repos:**
  - OmniBlocks/scratch-gui
  - OmniBlocks/omniblocks.github.io

### Summary
The UI always displayed the fallback app version instead of the latest tag-derived version.

### Root Causes
- The build script selected the most recent tag reachable from HEAD (`git describe --tags --abbrev=0`) instead of the highest semantic version across all tags.
- The npm build needed APP_VERSION to be explicitly passed so webpack could inject it at compile time.

### Fix
- In omniblocks.github.io build script (`build-omniblocks.sh`):
  - Fetch all tags and select the highest version:
    ```bash
    git fetch --tags --unshallow 2>/dev/null || git fetch --tags
    APP_VERSION="$(git tag -l 'v*' | sort -V | tail -n1)"
    ```
  - Explicitly pass the environment variable to the build:
    ```bash
    APP_VERSION="$APP_VERSION" npm run build
    ```
- In scratch-gui webpack config, ensure DefinePlugin injects the variable:
  ```javascript
  new webpack.DefinePlugin({
    'process.env.APP_VERSION': JSON.stringify(process.env.APP_VERSION || ''),
    // ...other envs
  })
  ```

### Verification
- Build logs showed:
  - "APP_VERSION from env: <expected>"
  - "Will inject: \"<expected>\""
- The UI now displays the correct version derived from the latest tag.

### References
- Issue: https://github.com/OmniBlocks/scratch-gui/issues/154
- Files:
  - omniblocks.github.io/build-omniblocks.sh
  - scratch-gui/webpack.config.js
  - scratch-gui/src/lib/brand.js