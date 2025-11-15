# def.yaml

## File Metadata
- **Path**: `server/tests/apigw/testdata/prefilter_query_n_routes/def.yaml`
- **Size**: 379 bytes
- **Language**: yaml
- **Lines**: 20

## Source Code

```yaml
apigateway:
  - endpoint: /a
    method: GET
    enabled: true
    filters:
      - ref: "queryParam"
        kind: "prefilter"
        enabled: true
        params:
          expr: "p == \"a\""

  - endpoint: /b
    method: GET
    enabled: true
    filters:
      - ref: "queryParam"
        kind: "prefilter"
        enabled: true
        params:
          expr: "p == \"b\""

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

