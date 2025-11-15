# dependabot.yml

## File Metadata
- **Path**: `.github/dependabot.yml`
- **Size**: 627 bytes
- **Language**: yaml
- **Lines**: 17

## Source Code

```yaml
# To get started with Dependabot version updates, you'll need to specify which
# package ecosystems to update and where the package manifests are located.
# Please see the documentation for all configuration options:
# https://docs.github.com/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file

version: 2
updates:
  - package-ecosystem: "npm" # See documentation for possible values
    directories:
      - "/client/web/*"
      - "/lib/*"
    schedule:
      interval: "weekly"
  - package-ecosystem: "gomod"
    directory: "/server"
    schedule:
      interval: "weekly"

```



## Overview

To get started with Dependabot version updates, you'll need to specify which
package ecosystems to update and where the package manifests are located.
Please see the documentation for all configuration options:
https://docs.github.com/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file

This file contains 17 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

