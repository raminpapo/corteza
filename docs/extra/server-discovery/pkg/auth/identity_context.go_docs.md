# identity_context.go

## File Metadata
- **Path**: `extra/server-discovery/pkg/auth/identity_context.go`
- **Size**: 221 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package auth

import (
	"context"
)

type (
	identityCtxKey struct{}
)

func SetIdentityToContext(ctx context.Context, identity Identifiable) context.Context {
	return context.WithValue(ctx, identityCtxKey{}, identity)
}

```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: SetIdentityToContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

