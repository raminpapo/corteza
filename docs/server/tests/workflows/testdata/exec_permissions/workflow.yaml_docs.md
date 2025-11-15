# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/exec_permissions/workflow.yaml`
- **Size**: 222 bytes
- **Language**: yaml
- **Lines**: 16

## Source Code

```yaml
workflows:
  wf:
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
      executors:
        - execute

```



## Overview

This is a yaml file.

This file contains 16 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

