# stale-issues.yml

## File Metadata
- **Path**: `.github/workflows/stale-issues.yml`
- **Size**: 744 bytes
- **Language**: yaml
- **Lines**: 27

## Source Code

```yaml
# This workflow warns and then closes issues and PRs that have had no activity for a specified amount of time.
#
# You can adjust the behavior by modifying this file.
# For more information, see:
# https://github.com/actions/stale
name: Mark stale issues and pull requests

on:
  schedule:
  - cron: '27 6 * * *'

jobs:
  stale:
    runs-on: ubuntu-20.04
    permissions:
      issues: write
      pull-requests: write

    steps:
    - uses: actions/stale@v3
      with:
        repo-token: ${{ secrets.GITHUB_TOKEN }}
        stale-issue-message: 'Stale issue message'
        stale-pr-message: 'Stale pull request message'
        stale-issue-label: 'no-issue-activity'
        stale-pr-label: 'no-pr-activity'
        days-before-close: -1

```



## Overview

This workflow warns and then closes issues and PRs that have had no activity for a specified amount of time.

You can adjust the behavior by modifying this file.
For more information, see:
https://github.com/actions/stale

This file contains 27 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

