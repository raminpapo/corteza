# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0017_subworkflows/workflow.yaml`
- **Size**: 954 bytes
- **Language**: yaml
- **Lines**: 44

## Source Code

```yaml
workflows:
  sub:
    enabled: true
    trace: true

    steps:
      - stepID: 1
        kind: expressions
        arguments:
          - { target: breadcrumbs, expr: 'breadcrumbs + " + sub"' }
      - stepID: 2
        kind: termination

    paths:
      - { parentID: 1, childID: 2 }

  main:
    enabled: true
    trace: true
    triggers:
      - enabled: true
        stepID: 1

    steps:
      - stepID: 1
        kind: expressions
        arguments:
          - { target: scope4sub, type: Vars }
          - { target: scope4sub.breadcrumbs, value: 'main' }

      - stepID: 2
        kind: exec-workflow
        arguments:
          - { target: workflow, type: Handle, value: "sub" }
          - { target: scope,    type: Vars,   source: scope4sub }
        results:
          - { target: out, source: breadcrumbs }

      - stepID: 3
        kind: termination

    paths:
      - { parentID: 1, childID: 2 }
      - { parentID: 2, childID: 3 }

```



## Overview

This is a yaml file.

This file contains 44 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

