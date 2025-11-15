# def.yaml

## File Metadata
- **Path**: `server/tests/apigw/testdata/prefilter_header_n_routes/def.yaml`
- **Size**: 371 bytes
- **Language**: yaml
- **Lines**: 20

## Source Code

```yaml
apigateway:
  - endpoint: /a
    method: GET
    enabled: true
    filters:
      - ref: "header"
        kind: "prefilter"
        enabled: true
        params:
          expr: "P == \"a\""

  - endpoint: /b
    method: GET
    enabled: true
    filters:
      - ref: "header"
        kind: "prefilter"
        enabled: true
        params:
          expr: "P == \"b\""

```



## Overview

This is a yaml file.

This file contains 20 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

