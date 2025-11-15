# user_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/user_unmarshal.go`
- **Size**: 386 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

func newUser(u *types.User) *user {
	return &user{
		u: u,
	}
}

func (u *user) MarshalEnvoy() ([]resource.Interface, error) {
	return envoy.CollectNodes(
		resource.NewUser(u.u),
	)
}

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: newUser, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

