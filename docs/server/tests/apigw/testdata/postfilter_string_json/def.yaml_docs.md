# def.yaml

## File Metadata
- **Path**: `server/tests/apigw/testdata/postfilter_string_json/def.yaml`
- **Size**: 802 bytes
- **Language**: yaml
- **Lines**: 38

## Source Code

```yaml
apigateway:
  - endpoint: /json/string
    method: GET
    enabled: true
    filters:
      - ref: response
        kind: postfilter
        enabled: true
        params:
          input:
            expr: toJSON(test)
            type: String
          header:
            Content-Type: [ application/json ]
      - ref: workflow
        kind: processer
        enabled: true
        params:
          workflow: 'test_variable_json'

workflows:
  - id: 1
    enabled: true
    trace: false
    handle: test_variable_json
    meta:
      name: Test variable
    triggers:
      - enabled: true
        stepID: 1
    steps:
      - stepID: 1
        kind: expressions
        arguments:
          - target: test
            type: Any
            expr: |
              {"foo":"bar","baz":{"1":1, "2":2}}

```



## Overview

This is a yaml file.

This file contains 38 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

