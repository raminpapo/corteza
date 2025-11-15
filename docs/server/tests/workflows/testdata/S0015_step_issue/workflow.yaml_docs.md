# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0015_step_issue/workflow.yaml`
- **Size**: 1,741 bytes
- **Language**: yaml
- **Lines**: 83

## Source Code

```yaml
workflows:
  case1:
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
        arguments: [ { target: bar, type: Integer, expr: "50" } ]
      - stepID: 3
        kind: gateway
        ref: excl

    paths:
      - { parentID: 1, childID: 2 }

  case2:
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
        arguments: [ { target: bar, type: Integer, expr: "50" } ]
      - stepID: 3
        kind: gateway
        ref: incl

    paths:
      - { parentID: 1, childID: 2 }

  case3:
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
        arguments: [ { target: bar, type: Integer, expr: "50" } ]
      - stepID: 3
        kind: function
        ref: logInfo

    paths:
      - { parentID: 1, childID: 2 }

  case4:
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
        arguments: [ { target: bar, type: Integer, expr: "50" } ]
      - stepID: 3
        kind: iterator

    paths:
      - { parentID: 1, childID: 2 }

```



## Overview

This is a yaml file.

This file contains 83 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

