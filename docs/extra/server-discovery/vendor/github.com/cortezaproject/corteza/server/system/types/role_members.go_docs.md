# role_members.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/system/types/role_members.go`
- **Size**: 157 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package types

type (
	RoleMember struct {
		RoleID uint64
		UserID uint64
	}

	RoleMemberFilter struct {
		RoleID uint64
		UserID uint64
		Limit  uint
	}
)

```



## Overview

This is a go file.

This file contains 14 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

