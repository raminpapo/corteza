# handlers.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/logger/handlers.go`
- **Size**: 302 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package logger

import (
	"net/http"

	"go.uber.org/zap"
)

// LogParamError for loggin invalid params
func LogParamError(name string, r *http.Request, err error) {
	ContextValue(r.Context()).Debug(
		"invalid params for REST controller "+name,
		zap.Error(err),
		zap.String("controller", name),
	)
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: LogParamError

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

