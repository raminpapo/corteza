# role.proto

## File Metadata
- **Path**: `def/protobuf/system/role.proto`
- **Size**: 335 bytes
- **Language**: text
- **Lines**: 21

## Source Code

```text
syntax = "proto3";

package system;
option go_package = "proto";

service Roles {
    rpc Find(FindRoleRequest) returns (FindRoleResponse);
}

message FindRoleRequest {}

message FindRoleResponse {
    repeated Role roles = 1;
}

message Role {
    uint64  ID          = 1;
    string  handle      = 2;
    string  name        = 3;
}


```



## Overview

This is a text file.

This file contains 21 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

