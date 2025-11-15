# def.yaml

## File Metadata
- **Path**: `server/tests/apigw/testdata/prefilter_header_passing/def.yaml`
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
      - ref: "header"
        kind: "prefilter"
        enabled: true
        params:
          expr: "Token == \"super-secret-token\""

  - endpoint: /test-hyphen
    method: GET
    enabled: true
    filters:
      - ref: "header"
        kind: "prefilter"
        enabled: true
        params:
          expr: "headers[\"Accept-Language\"] == \"fr-CH, fr;q=0.9\""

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

