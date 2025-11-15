# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/invoker_and_runner_in_scope/workflow.yaml`
- **Size**: 468 bytes
- **Language**: yaml
- **Lines**: 33

## Source Code

```yaml
workflows:
  invoker:
    enabled: true
    trace: true
    triggers:
      - enabled: true
        stepID: 1

    steps:
      - stepID: 1
        kind: termination

    paths: []
    allow:
      wf-invokers:
        - execute

  runner:
    enabled: true
    trace: true
    runAs: wf-runner
    triggers:
      - enabled: true
        stepID: 1

    steps:
      - stepID: 1
        kind: termination

    paths: []
    allow:
      wf-invokers:
        - execute

```



## Overview

This is a yaml file.

This file contains 33 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

