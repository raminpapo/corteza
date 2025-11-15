# 1300_workflows.yaml

## File Metadata
- **Path**: `server/tests/compose/testdata/namespace_export_automation/data_model/1300_workflows.yaml`
- **Size**: 742 bytes
- **Language**: yaml
- **Lines**: 36

## Source Code

```yaml
workflows:
  wf1:
    meta:
      name: wf1
    enabled: true
    keepSessions: 0
    triggers:
      - resourceType: compose:record
        eventType: beforeCreate
        constraints:
          - name: namespace.handle
            op: =
            values:
              - ns1
        enabled: true
        stepID: 4
    steps:
      - id: 4
        kind: prompt
        ref: alert
        arguments:
          - target: message
            source: ""
            expr: ""
            value: Test
            type: String
            tests: []
        results: []
        meta:
          name: ""
          description: ""
          visual:
            id: "4"
            parent: "1"
            value: null
            xywh: [0, 0, 0, 0]

```



## Overview

This is a yaml file.

This file contains 36 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

