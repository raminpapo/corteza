# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0011_termination_explicit/workflow.yaml`
- **Size**: 346 bytes
- **Language**: yaml
- **Lines**: 19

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
        kind: expressions
        arguments:
          - { "target": "test", "value": "42", "type": "Any" }

      - stepID: 11
        kind: termination

    paths:
      - { parentID: 10, childID: 11 }

```



## Overview

This is a yaml file.

This file contains 19 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

