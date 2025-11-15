# jwt_handler.yaml

## File Metadata
- **Path**: `server/automation/automation/jwt_handler.yaml`
- **Size**: 690 bytes
- **Language**: yaml
- **Lines**: 30

## Source Code

```yaml
imports:
  - io

functions:
  generate:
    meta:
      short: Generate JWT
    params:
      scope:
        require: false
        types:
          - { wf: String }
      header:
        required: true
        types:
          - { wf: Vars,   suffix: Vars, go: 'map[string]expr.TypedValue' }
          - { wf: String, suffix: String }
      payload:
        required: true
        types:
          - { wf: Vars,   suffix: Vars, go: 'map[string]expr.TypedValue' }
          - { wf: String, suffix: String }
      secret:
        required: true
        types:
          - { wf: String, suffix: String }
          - { wf: Reader, suffix: Stream }
    results:
      token:
        wf: String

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

