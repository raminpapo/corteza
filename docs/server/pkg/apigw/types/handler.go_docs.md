# handler.go

## File Metadata
- **Path**: `server/pkg/apigw/types/handler.go`
- **Size**: 471 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package types

import (
	"fmt"
	"net/http"
)

type (
	HTTPHandler interface {
		Handler() HandlerFunc
	}

	HTTPErrorHandler interface {
		Handler() ErrorHandlerFunc
	}

	Handler interface {
		HTTPHandler
		fmt.Stringer

		New(Config) Handler
		Merge([]byte, Config) (Handler, error)
		Meta() FilterMeta
		Enabled() bool
	}

	HandlerFunc      func(rw http.ResponseWriter, r *http.Request) error
	ErrorHandlerFunc func(rw http.ResponseWriter, r *http.Request, err error)
)

```



## Overview

This is a go file.

This file contains 29 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

