# global_rbac_1.yaml

## File Metadata
- **Path**: `server/pkg/envoy/yaml/testdata/global_rbac_1.yaml`
- **Size**: 852 bytes
- **Language**: yaml
- **Lines**: 52

## Source Code

```yaml
allow:
  authenticated:
    corteza::compose/:
      - access

    corteza::compose:namespace/*:
      - read

    corteza::compose:module/*/*:
      - read

    corteza::compose:page/*/*:
      - read

    corteza::compose:chart/*/*:
      - read

  admins:
    corteza::compose/:
      - access
      - grant
      - settings.read
      - settings.manage
      - namespace.create

    corteza::compose:namespace/*:
      - read
      - update
      - delete
      - manage
      - page.create
      - module.create
      - chart.create

    corteza::compose:module/*/*:
      - read
      - update
      - delete
      - record.create
      - record.read
      - record.update
      - record.delete

    corteza::compose:chart/*/*:
      - read
      - update
      - delete

    corteza::compose:page/*/*:
      - read
      - update
      - delete

```



## Overview

This is a yaml file.

This file contains 52 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

