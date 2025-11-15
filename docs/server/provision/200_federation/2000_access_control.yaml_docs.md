# 2000_access_control.yaml

## File Metadata
- **Path**: `server/provision/200_federation/2000_access_control.yaml`
- **Size**: 679 bytes
- **Language**: yaml
- **Lines**: 38

## Source Code

```yaml
allow:
  admin:
    corteza::federation/:
      - grant
      - pair
      - settings.read
      - settings.manage
      - node.create
      - nodes.search

    corteza::federation:node/*:
      - manage
      - module.create

    corteza::federation:exposed-module/*:
      - manage

    corteza::federation:shared-module/*:
      - map

  federation:
    corteza::federation/:
      - grant
      - pair
      - settings.read
      - settings.manage
      - node.create
      - nodes.search

    corteza::federation:node/*:
      - manage
      - module.create

    corteza::federation:exposed-module/*/*:
      - manage

    corteza::federation:shared-module/*/*:
      - map

```



## Overview

This is a yaml file.

This file contains 38 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

