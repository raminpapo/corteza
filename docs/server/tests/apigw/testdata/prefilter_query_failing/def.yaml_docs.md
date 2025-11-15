# def.yaml

## File Metadata
- **Path**: `server/tests/apigw/testdata/prefilter_query_failing/def.yaml`
- **Size**: 435 bytes
- **Language**: yaml
- **Lines**: 21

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
          expr: "foo-bar == \"encrypted-string\""


```



## Overview

This is a yaml file.

This file contains 21 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

