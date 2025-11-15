# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/iterator_sequence_complex/workflow.yaml`
- **Size**: 720 bytes
- **Language**: yaml
- **Lines**: 30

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
        ref: loopSequence
        arguments:
          - { target: "first", expr: "2", type: "Integer"}
          - { target: "last", expr: "5", type: "Integer"}
          - { target: "step", expr: "2", type: "Integer"}
        results:
          - { target: "i", expr: "counter" }
          - { target: "first", expr: "isFirst" }
          - { target: "last", expr: "isLast" }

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

This file contains 30 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

