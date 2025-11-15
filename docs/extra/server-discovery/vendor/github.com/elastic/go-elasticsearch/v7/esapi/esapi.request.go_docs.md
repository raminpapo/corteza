# esapi.request.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/elastic/go-elasticsearch/v7/esapi/esapi.request.go`
- **Size**: 673 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
// Licensed to Elasticsearch B.V. under one or more agreements.
// Elasticsearch B.V. licenses this file to you under the Apache 2.0 License.
// See the LICENSE file in the project root for more information.

package esapi

import (
	"context"
	"io"
	"net/http"
)

const (
	headerContentType = "Content-Type"
)

var (
	headerContentTypeJSON = []string{"application/json"}
)

// Request defines the API request.
//
type Request interface {
	Do(ctx context.Context, transport Transport) (*Response, error)
}

// newRequest creates an HTTP request.
//
func newRequest(method, path string, body io.Reader) (*http.Request, error) {
	return http.NewRequest(method, path, body)
}

```



## Overview

Licensed to Elasticsearch B.V. under one or more agreements.
Elasticsearch B.V. licenses this file to you under the Apache 2.0 License.
See the LICENSE file in the project root for more information.

This file contains 31 lines of go code.

## Detailed Analysis

**Types**: Request

**Functions**: newRequest

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

