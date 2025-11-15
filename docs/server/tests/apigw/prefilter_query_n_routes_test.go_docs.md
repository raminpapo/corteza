# prefilter_query_n_routes_test.go

## File Metadata
- **Path**: `server/tests/apigw/prefilter_query_n_routes_test.go`
- **Size**: 765 bytes
- **Language**: go
- **Lines**: 46

## Source Code

```go
package apigw

import (
	"net/http"
	"testing"
)

func Test_prefilter_query_n_routes(t *testing.T) {
	var (
		_, h, _ = setupScenario(t)
	)

	// First (a) route query validation
	h.apiInit().
		Get("/a").
		Query("p", "a").
		Header("Accept", "application/json").
		Expect(t).
		Status(http.StatusOK).
		End()

	h.apiInit().
		Get("/a").
		Query("p", "b").
		Header("Accept", "application/json").
		Expect(t).
		Status(http.StatusBadRequest).
		End()

	// Second (b) route query validation
	h.apiInit().
		Get("/b").
		Query("p", "b").
		Header("Accept", "application/json").
		Expect(t).
		Status(http.StatusOK).
		End()

	h.apiInit().
		Get("/b").
		Query("p", "a").
		Header("Accept", "application/json").
		Expect(t).
		Status(http.StatusBadRequest).
		End()
}

```



## Overview

This is a go file.

This file contains 46 lines of go code.

## Detailed Analysis

**Functions**: Test_prefilter_query_n_routes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

