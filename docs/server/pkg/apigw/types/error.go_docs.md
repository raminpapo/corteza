# error.go

## File Metadata
- **Path**: `server/pkg/apigw/types/error.go`
- **Size**: 491 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package types

import (
	"net/http"

	"github.com/cortezaproject/corteza/server/pkg/errors"
	"go.uber.org/zap"
)

type (
	DefaultErrorHandler struct {
		log *zap.Logger
	}
)

func NewDefaultErrorHandler(log *zap.Logger) DefaultErrorHandler {
	return DefaultErrorHandler{
		log: log,
	}
}

func (h DefaultErrorHandler) Handler() ErrorHandlerFunc {
	return func(rw http.ResponseWriter, r *http.Request, err error) {
		errors.ProperlyServeHTTP(rw, r, err, true)
		h.log.Error(err.Error())
	}
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: NewDefaultErrorHandler, Handler

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

