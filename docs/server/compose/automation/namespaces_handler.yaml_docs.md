# namespaces_handler.yaml

## File Metadata
- **Path**: `server/compose/automation/namespaces_handler.yaml`
- **Size**: 643 bytes
- **Language**: yaml
- **Lines**: 29

## Source Code

```yaml
prefix: compose

imports:
  - github.com/cortezaproject/corteza/server/compose/types

params:
  namespaceLookup: &namespaceLookup
    required: true
    types:
      - { wf: ID,               }
      - { wf: Handle,           }
      - { wf: ComposeNamespace, suffix: res }

  rvNamespace: &rvNamespace
    wf: ComposeNamespace

functions:
  lookup:
    meta:
      short: Compose namespace lookup
      description: Find specific namespace by ID or handle
    labels:
      lookup: "step"
      namespace: "step,workflow"
      compose: "step,workflow"
    params:
      namespace: *namespaceLookup
    results:
      namespace: *rvNamespace

```



## Overview

This is a yaml file.

This file contains 29 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

