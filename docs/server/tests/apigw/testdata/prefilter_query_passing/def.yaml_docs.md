# def.yaml

## File Metadata
- **Path**: `server/tests/apigw/testdata/prefilter_query_passing/def.yaml`
- **Size**: 446 bytes
- **Language**: yaml
- **Lines**: 20

## Source Code

```yaml
apigateway:
  - endpoint: /test
    method: GET
    enabled: true
    filters:
      - ref: "queryParam"
        kind: "prefilter"
        enabled: true
        params:
          expr: "token == \"super-secret-token\""

  - endpoint: /test-hyphen
    method: GET
    enabled: true
    filters:
      - ref: "queryParam"
        kind: "prefilter"
        enabled: true
        params:
          expr: "params[\"foo-bar\"] == \"encrypted-string\""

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

