# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0012_termination_implicit/workflow.yaml`
- **Size**: 250 bytes
- **Language**: yaml
- **Lines**: 13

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

```



## Overview

This is a yaml file.

This file contains 13 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

