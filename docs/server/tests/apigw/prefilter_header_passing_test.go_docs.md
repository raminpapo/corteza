# prefilter_header_passing_test.go

## File Metadata
- **Path**: `server/tests/apigw/prefilter_header_passing_test.go`
- **Size**: 473 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package apigw

import (
	"net/http"
	"testing"
)

func Test_prefilter_header_passing(t *testing.T) {
	var (
		_, h, _ = setupScenario(t)
	)

	h.apiInit().
		Get("/test").
		Header("Accept", "application/json").
		Header("Token", "super-secret-token").
		Expect(t).
		Status(http.StatusOK).
		End()

	h.apiInit().
		Get("/test-hyphen").
		Header("Accept-Language", "fr-CH, fr;q=0.9").
		Header("Token", "super-secret-token").
		Expect(t).
		Status(http.StatusOK).
		End()
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: Test_prefilter_header_passing

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

