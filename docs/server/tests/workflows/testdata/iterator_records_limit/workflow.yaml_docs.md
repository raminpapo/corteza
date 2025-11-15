# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/iterator_records_limit/workflow.yaml`
- **Size**: 769 bytes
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
        ref: composeRecordsEach
        arguments:
          - { "target": "module", "value": "mod1", "type": "Handle" }
          - { "target": "namespace", "value": "ns1", "type": "Handle" }
          - { "target": "limit", "value": "2", "type": "UnsignedInteger" }
        results:
          - { "target": "r", "expr": "record" }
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

This file contains 30 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

