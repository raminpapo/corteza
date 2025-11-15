# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/S0003_create_user/workflow.yaml`
- **Size**: 578 bytes
- **Language**: yaml
- **Lines**: 24

## Source Code

```yaml
workflows:
  create-user:
    enabled: true
    trace: true
    triggers:
      - enabled: true
        stepID: 1

    steps:
      - stepID: 1
        kind: expressions
        arguments:
          - { target: dummy,       type: User }
          - { target: dummy.email, type: String, value: "some.email@domain.tld" }
          - { target: dummy.name,  type: String, value: "Not Sure" }

      - stepID: 2
        kind: function
        ref: usersCreate
        arguments:
          - { target: user, type: User, expr: "dummy" }

    paths:
      - { parentID: 1, childID: 2 }

```



## Overview

This is a yaml file.

This file contains 24 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

