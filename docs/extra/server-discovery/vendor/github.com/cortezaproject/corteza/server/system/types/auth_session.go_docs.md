# auth_session.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/system/types/auth_session.go`
- **Size**: 277 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
package types

import (
	"time"
)

type (
	AuthSession struct {
		ID         string
		Data       []byte
		ExpiresAt  time.Time
		CreatedAt  time.Time
		UserID     uint64
		RemoteAddr string
		UserAgent  string
	}

	AuthSessionFilter struct {
		UserID uint64
		Limit  uint
	}
)

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

