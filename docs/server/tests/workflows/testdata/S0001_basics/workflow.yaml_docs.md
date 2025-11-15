# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0001_basics/workflow.yaml`
- **Size**: 393 bytes
- **Language**: yaml
- **Lines**: 18

## Source Code

```yaml
workflows:
  basic:
    enabled: true
    trace: true
    triggers:
      - enabled: true
        stepID: 1

    steps:
      - stepID: 1
        kind: expressions
        arguments: [ { target: foo, type: Integer, expr: "40" } ]
      - stepID: 2
        kind: expressions
        arguments: [ { target: foo, type: Integer, expr: "foo + 2" } ]

    paths:
      - { parentID: 1, childID: 2 }

```



## Overview

This is a yaml file.

This file contains 18 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

