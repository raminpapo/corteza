# postfilter_string_kv_test.go

## File Metadata
- **Path**: `server/tests/apigw/postfilter_string_kv_test.go`
- **Size**: 303 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
package apigw

import (
	"net/http"
	"testing"
)

func Test_postfilter_string_kv(t *testing.T) {
	var (
		_, h, _ = setupScenario(t)
	)

	h.apiInit().
		Get("/json/kv").
		Header("Accept", "application/json").
		Expect(t).
		Status(http.StatusOK).
		Body("{\"baz\":\"123\",\"foo\":\"bar\"}").
		End()
}

```



## Overview

This is a go file.

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: Test_postfilter_string_kv

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

