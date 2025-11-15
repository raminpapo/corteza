# http.go

## File Metadata
- **Path**: `server/system/scim/http.go`
- **Size**: 602 bytes
- **Language**: go
- **Lines**: 32

## Source Code

```go
package scim

import (
	"encoding/json"
	"go.uber.org/zap"
	"net/http"
)

func send(w http.ResponseWriter, status int, payload interface{}) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)

	if status == http.StatusNoContent || payload == nil {
		return
	}

	if err := json.NewEncoder(w).Encode(payload); err != nil {
		log.Error("could not encode payload", zap.Error(err))
	}
}

func sendError(w http.ResponseWriter, err error) {
	var (
		status = http.StatusInternalServerError
	)

	if er, ok := err.(*errorResponse); ok {
		status = er.Status
	}

	send(w, status, err)
}

```



## Overview

This is a go file.

This file contains 32 lines of go code.

## Detailed Analysis

**Functions**: send, sendError

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

