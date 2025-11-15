# context.go

## File Metadata
- **Path**: `server/vendor/github.com/gorilla/csrf/context.go`
- **Size**: 539 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
// +build go1.7

package csrf

import (
	"context"
	"net/http"

	"github.com/pkg/errors"
)

func contextGet(r *http.Request, key string) (interface{}, error) {
	val := r.Context().Value(key)
	if val == nil {
		return nil, errors.Errorf("no value exists in the context for key %q", key)
	}

	return val, nil
}

func contextSave(r *http.Request, key string, val interface{}) *http.Request {
	ctx := r.Context()
	ctx = context.WithValue(ctx, key, val)
	return r.WithContext(ctx)
}

func contextClear(r *http.Request) {
	// no-op for go1.7+
}

```



## Overview

+build go1.7

This file contains 29 lines of go code.

## Detailed Analysis

**Functions**: contextGet, contextSave, contextClear

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

