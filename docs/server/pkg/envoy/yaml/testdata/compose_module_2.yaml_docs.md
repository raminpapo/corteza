# compose_module_2.yaml

## File Metadata
- **Path**: `server/pkg/envoy/yaml/testdata/compose_module_2.yaml`
- **Size**: 423 bytes
- **Language**: yaml
- **Lines**: 17

## Source Code

```yaml
namespace: crm
modules:
  Account:
    name: Expressions
    fields:
      full:
        expressions:
          valueExpr: "a > b"
          sanitizers: [ "trim(value)" ]
          validators:
            - test: 'a == ""'
              error: Value should not be empty
          disableDefaultValidators: true
      validatorKV:
        expressions:
          validators:
            'value == ""': Value should be filled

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

