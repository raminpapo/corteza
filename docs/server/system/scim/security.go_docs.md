# security.go

## File Metadata
- **Path**: `server/system/scim/security.go`
- **Size**: 343 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package scim

import (
	"context"
	"net/http"

	"github.com/cortezaproject/corteza/server/pkg/auth"
)

type (
	getSecurityContextFn func(r *http.Request) context.Context
)

// Set service user to request's identity
func getSecurityContext(r *http.Request) context.Context {
	return auth.SetIdentityToContext(r.Context(), auth.ServiceUser())
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: getSecurityContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

