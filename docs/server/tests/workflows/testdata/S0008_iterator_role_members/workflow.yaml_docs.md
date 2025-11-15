# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0008_iterator_role_members/workflow.yaml`
- **Size**: 615 bytes
- **Language**: yaml
- **Lines**: 28

## Source Code

```yaml
workflows:
  testing:
    enabled: true
    trace: true
    triggers:
      - enabled: true
        stepID: 10

    steps:
      - stepID: 10
        kind: iterator
        ref: rolesEachMember
        arguments:
          - { "target": "lookup", "value": "r1", "type": "Handle" }
        results:
          - { "target": "u", "expr": "user" }
          - { "target": "i", "expr": "index" }
          - { "target": "t", "expr": "total" }

      - stepID: 11
        kind: continue

      - stepID: 12
        kind: termination

    paths:
      - { parentID: 10, childID: 11 }
      - { parentID: 10, childID: 12 }

```



## Overview

This is a yaml file.

This file contains 28 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

