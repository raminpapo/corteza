# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0009_iterator_templates/workflow.yaml`
- **Size**: 625 bytes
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
        ref: templatesEach
        arguments:
          - { "target": "incTotal", "value": "false", "type": "Boolean" }
        results:
          - { "target": "tpl", "expr": "template" }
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

