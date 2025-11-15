# nok_module_missing_field_sensitivity_level.json

## File Metadata
- **Path**: `server/tests/dal/testdata/generic/nok_module_missing_field_sensitivity_level.json`
- **Size**: 611 bytes
- **Language**: json
- **Lines**: 38

## Source Code

```json
{
  "name": "internal_non_partitioned",
  "handle": "internal_non_partitioned",

  "config": {
    "dal": {
      "connectionID": "0",
      "operations": [],
      "partitioned": false
    },
    "privacy": {
      "sensitivityLevelID": "0",
      "usageDisclosure": "A"
    }
  },

  "fields": [
    {
      "name": "name",
      "kind": "String",

      "config": {
        "privacy": {
          "sensitivityLevelID": "42",
          "usageDisclosure": "A"
        }
      }
    },
    {
      "name": "email",
      "kind": "Email"
    },
    {
      "name": "a_number",
      "kind": "Number"
    }
  ]
}

```



## Overview

This is a json file.

This file contains 38 lines of json code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

