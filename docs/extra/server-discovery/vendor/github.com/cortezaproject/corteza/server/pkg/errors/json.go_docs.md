# json.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/errors/json.go`
- **Size**: 681 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package errors

import (
	"encoding/json"

	"github.com/cortezaproject/corteza/server/pkg/locale"
)

func (e Error) MarshalJSON() ([]byte, error) {
	return json.Marshal(struct {
		Message string   `json:"message"`
		Meta    meta     `json:"meta,omitempty"`
		Stack   []*frame `json:"stack,omitempty"`
		Wrap    error    `json:"wrap,omitempty"`
	}{
		Message: e.Error(),
		Meta:    e.meta,
		Stack:   e.stack,
		Wrap:    e.wrap,
	})
}

func (e Error) Translate(tr func(string, string, ...string) string) error {
	if msg := tr(e.meta.AsString(locale.ErrorMetaNamespace{}), e.meta.AsString(locale.ErrorMetaKey{}), e.meta.pairs()...); len(msg) > 0 {
		e.message = msg
	}

	return &e
}

```



## Overview

This is a go file.

This file contains 29 lines of go code.

## Detailed Analysis

**Functions**: MarshalJSON, Translate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

