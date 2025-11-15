# auth_oa2token.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/system/types/auth_oa2token.go`
- **Size**: 415 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package types

import (
	"time"

	sqlxTypes "github.com/jmoiron/sqlx/types"
)

type (
	AuthOa2token struct {
		ID         uint64
		Code       string
		Access     string
		Refresh    string
		ExpiresAt  time.Time
		CreatedAt  time.Time
		Data       sqlxTypes.JSONText
		ClientID   uint64
		UserID     uint64
		RemoteAddr string
		UserAgent  string
	}

	AuthOa2tokenFilter struct {
		UserID uint64
		Limit  uint
	}
)

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

