# nok_connection_invalid_type.json

## File Metadata
- **Path**: `server/tests/dal/testdata/generic/nok_connection_invalid_type.json`
- **Size**: 577 bytes
- **Language**: json
- **Lines**: 32

## Source Code

```json
{
  "handle": "test_connection",
  "type": "corteza::system:primary-dal-connection",

  "meta": {
    "name": "Test Connection",
    "location": {
      "geometry": {
        "type": "",
        "coordinates": null
      },
      "properties": {
        "name": ""
      }
    },
    "ownership": ""
  },

  "config": {
    "dal": {
      "modelIdent": "compose_record",

      "type": "corteza::dal:connection:dsn",
      "params": {
        "dsn": "sqlite3://file::memory:?cache=shared&mode=memory"
      }
    },
    "privacy": {
      "sensitivityLevelID": "0"
    }
  }
}

```



## Overview

This is a json file.

This file contains 32 lines of json code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

