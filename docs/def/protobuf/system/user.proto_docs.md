# user.proto

## File Metadata
- **Path**: `def/protobuf/system/user.proto`
- **Size**: 621 bytes
- **Language**: text
- **Lines**: 34

## Source Code

```text
syntax = "proto3";

package system;
option go_package = "proto";

service Users {
    rpc MakeJWT(MakeJWTUserRequest) returns (MakeJWTUserResponse);
    rpc FindByID(FindByIDUserRequest) returns (FindByIDUserResponse);
}

message MakeJWTUserRequest {
	uint64    userID    = 1;
}

message MakeJWTUserResponse {
	string    JWT       = 1;
}

message FindByIDUserRequest {
	uint64    userID    = 1;
}

message FindByIDUserResponse {
	User      user      = 1;
}

message User {
    uint64  ID          = 1;
    string  email       = 2;
    string  handle      = 3;
    string  name        = 4;
    string  kind        = 5;
}


```



## Overview

This is a text file.

This file contains 34 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

