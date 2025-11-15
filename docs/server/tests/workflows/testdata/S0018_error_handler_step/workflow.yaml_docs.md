# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0018_error_handler_step/workflow.yaml`
- **Size**: 764 bytes
- **Language**: yaml
- **Lines**: 31

## Source Code

```yaml
workflows:
  error_handler_results:
    enabled: true
    trace: true
    triggers:
      - enabled: true
        stepID: 1

    steps:
      - stepID: 1
        kind: error-handler
        results:
          - { target: e, type: Any, expr: "error" }
          - { target: eM, type: String, expr: "errorMessage" }
          - { target: esID, type: Integer, expr: "errorStepID" }

      - stepID: 2
        kind: error
        arguments:
          - { target: message, type: String, value: "TestingError" }

      - stepID: 3
        kind: function
        ref: logInfo
        arguments:
          - { target: message, type: String, expr: "format(\"%s, %s, %d\", e, eM, esID)" }

    paths:
      - { parentID: 1, childID: 2 }
      - { parentID: 1, childID: 3 }


```



## Overview

This is a yaml file.

This file contains 31 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

