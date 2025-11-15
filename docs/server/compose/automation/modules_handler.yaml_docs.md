# modules_handler.yaml

## File Metadata
- **Path**: `server/compose/automation/modules_handler.yaml`
- **Size**: 784 bytes
- **Language**: yaml
- **Lines**: 37

## Source Code

```yaml
prefix: compose

imports:
  - github.com/cortezaproject/corteza/server/compose/types

params:
  moduleLookup: &moduleLookup
    required: true
    types:
      - { wf: ID,     }
      - { wf: Handle, }
      - { wf: ComposeModule,     suffix: res }

  namespaceLookup: &namespaceLookup
    required: true
    types:
      - { wf: ID,     }
      - { wf: Handle, }
      - { wf: ComposeNamespace,  suffix: res }

  rvModule: &rvModule
    wf: ComposeModule

functions:
  lookup:
    meta:
      short: Compose module lookup
      description: Find specific module by ID or handle
    params:
      module: *moduleLookup
      namespace: *namespaceLookup
    labels:
      lookup: "step"
      module: "step,workflow"
      compose: "step,workflow"
    results:
      module: *rvModule

```



## Overview

This is a yaml file.

This file contains 37 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

