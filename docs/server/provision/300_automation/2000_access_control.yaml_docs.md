# 2000_access_control.yaml

## File Metadata
- **Path**: `server/provision/300_automation/2000_access_control.yaml`
- **Size**: 626 bytes
- **Language**: yaml
- **Lines**: 34

## Source Code

```yaml
allow:
  admin:
    corteza::automation/:
      - grant
      - workflow.create
      - workflows.search
      - triggers.search
      - sessions.search

    corteza::automation:workflow/*:
      - read
      - update
      - delete
      - undelete
      - execute
      - triggers.manage
      - sessions.manage

  developer:
    corteza::automation/:
      - grant
      - workflow.create
      - workflows.search
      - triggers.search
      - sessions.search

    corteza::automation:workflow/*:
      - read
      - update
      - delete
      - undelete
      - execute
      - triggers.manage
      - sessions.manage

```



## Overview

This is a yaml file.

This file contains 34 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

