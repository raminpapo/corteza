# def.yaml

## File Metadata
- **Path**: `server/tests/apigw/testdata/processor_payload_simple/def.yaml`
- **Size**: 297 bytes
- **Language**: yaml
- **Lines**: 15

## Source Code

```yaml
apigateway:
  - endpoint: /test
    method: GET
    enabled: true
    filters:
      - ref: "payload"
        kind: "processer"
        enabled: true
        params:
          jsfunc: |
            const x = 10;
            const y = 20;
            const z = x + y;

            return x + y + z

```



## Overview

This is a yaml file.

This file contains 15 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

