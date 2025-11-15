# prefilter_query_failing_test.go

## File Metadata
- **Path**: `server/tests/apigw/prefilter_query_failing_test.go`
- **Size**: 477 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package apigw

import (
	"net/http"
	"testing"
)

func Test_prefilter_query_failing(t *testing.T) {
	var (
		_, h, _ = setupScenario(t)
	)

	h.apiInit().
		Get("/test").
		Query("token", "brute-force-guess").
		Header("Accept", "application/json").
		Expect(t).
		Status(http.StatusBadRequest).
		End()

	h.apiInit().
		Get("/test-hyphen").
		Query("foo-bar", "encrypted-string").
		Header("Accept", "application/json").
		Expect(t).
		Status(http.StatusBadRequest).
		End()
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: Test_prefilter_query_failing

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

