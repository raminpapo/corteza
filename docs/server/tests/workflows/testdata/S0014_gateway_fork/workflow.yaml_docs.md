# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0014_gateway_fork/workflow.yaml`
- **Size**: 1,005 bytes
- **Language**: yaml
- **Lines**: 46

## Source Code

```yaml
workflows:
  case1:
    enabled: true
    trace: true
    triggers:
      - enabled: true
        stepID: 10

    steps:
      - stepID: 10
        kind: gateway
        ref: fork

      - stepID: 11
        kind: function
        ref: logInfo
        arguments:
          - {target: "message", value: "log 1", type: "String"}
      - stepID: 12
        kind: function
        ref: logInfo
        arguments:
          - {target: "message", value: "log 2", type: "String"}
      - stepID: 13
        kind: function
        ref: logInfo
        arguments:
          - {target: "message", value: "log 3", type: "String"}

      - stepID: 14
        kind: gateway
        ref: join

      - stepID: 15
        kind: termination

    paths:
      - { parentID: 10, childID: 11 }
      - { parentID: 10, childID: 12 }
      - { parentID: 10, childID: 13 }

      - { parentID: 11, childID: 14 }
      - { parentID: 12, childID: 14 }
      - { parentID: 13, childID: 14 }

      - { parentID: 14, childID: 15 }

```



## Overview

This is a yaml file.

This file contains 46 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

