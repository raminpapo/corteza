# sink.go

## File Metadata
- **Path**: `server/system/rest/sink.go`
- **Size**: 312 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
package rest

import (
	"github.com/cortezaproject/corteza/server/pkg/auth"
	"net/http"
)

type Sink struct {
	svc interface {
		ProcessRequest(w http.ResponseWriter, r *http.Request)
	}

	sign auth.Signer
}

func (ctrl *Sink) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	ctrl.svc.ProcessRequest(w, r)
}

```



## Overview

This is a go file.

This file contains 18 lines of go code.

## Detailed Analysis

**Types**: Sink

**Functions**: ServeHTTP

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

