# api_base.proto

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/appengine/internal/base/api_base.proto`
- **Size**: 503 bytes
- **Language**: text
- **Lines**: 33

## Source Code

```text
// Built-in base types for API calls. Primarily useful as return types.

syntax = "proto2";
option go_package = "base";

package appengine.base;

message StringProto {
  required string value = 1;
}

message Integer32Proto {
  required int32 value = 1;
}

message Integer64Proto {
  required int64 value = 1;
}

message BoolProto {
  required bool value = 1;
}

message DoubleProto {
  required double value = 1;
}

message BytesProto {
  required bytes value = 1 [ctype=CORD];
}

message VoidProto {
}

```



## Overview

Built-in base types for API calls. Primarily useful as return types.

This file contains 33 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

