# errors.go

## File Metadata
- **Path**: `server/pkg/auth/errors.go`
- **Size**: 910 bytes
- **Language**: go
- **Lines**: 40

## Source Code

```go
package auth

import (
	"github.com/cortezaproject/corteza/server/pkg/errors"
	"github.com/cortezaproject/corteza/server/pkg/locale"
)

func errUnauthorized() error {
	return errors.New(
		errors.KindUnauthorized,

		"unauthorized",

		errors.Meta("type", "unauthorized"),

		// translation namespace & key
		errors.Meta(locale.ErrorMetaNamespace{}, "internal"),
		errors.Meta(locale.ErrorMetaKey{}, "auth.errors.unauthorized"),

		errors.StackSkip(1),
		errors.StackTrimAtFn("http.HandlerFunc.ServeHTTP"),
	)
}

func errUnauthorizedScope() error {
	return errors.New(
		errors.KindUnauthorized,

		"unauthorized scope",

		errors.Meta("type", "unauthorizedScope"),

		// translation namespace & key
		errors.Meta(locale.ErrorMetaNamespace{}, "internal"),
		errors.Meta(locale.ErrorMetaKey{}, "auth.errors.unauthorizedScope"),

		errors.StackSkip(1),
		errors.StackTrimAtFn("http.HandlerFunc.ServeHTTP"),
	)
}

```



## Overview

This is a go file.

This file contains 40 lines of go code.

## Detailed Analysis

**Functions**: errUnauthorized, errUnauthorizedScope

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

