# apigw_body_handler.yaml

## File Metadata
- **Path**: `server/automation/automation/apigw_body_handler.yaml`
- **Size**: 328 bytes
- **Language**: yaml
- **Lines**: 17

## Source Code

```yaml
name: apigwBody

imports:
  - github.com/cortezaproject/corteza/server/pkg/http

functions:
  read:
    meta:
      short: Read request body from integration gateway
    params:
      request:
        required: true
        types:
          - { wf: HttpRequest, go: '*http.Request' }
    results:
      body:
        wf: String

```



## Overview

This is a yaml file.

This file contains 17 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

