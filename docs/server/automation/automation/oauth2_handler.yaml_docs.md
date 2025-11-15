# oauth2_handler.yaml

## File Metadata
- **Path**: `server/automation/automation/oauth2_handler.yaml`
- **Size**: 524 bytes
- **Language**: yaml
- **Lines**: 29

## Source Code

```yaml
functions:
  authenticate:
    meta:
      short: "Authentication: OAUTH2"
    params:
      client:
        required: true
        types:
          - { wf: String }
      secret:
        required: true
        types:
          - { wf: String }
      scope:
        required: true
        types:
          - { wf: String }
      tokenUrl:
        required: true
        types:
          - { wf: String }
    results:
      accessToken:
        wf: String
      refreshToken:
        wf: String
      token:
        wf: Any


```



## Overview

This is a yaml file.

This file contains 29 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

