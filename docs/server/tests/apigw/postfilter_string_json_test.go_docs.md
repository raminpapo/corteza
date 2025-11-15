# postfilter_string_json_test.go

## File Metadata
- **Path**: `server/tests/apigw/postfilter_string_json_test.go`
- **Size**: 451 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
package apigw

import (
	"net/http"
	"testing"
)

func Test_postfilter_string_json(t *testing.T) {
	var (
		_, h, _ = setupScenario(t)
	)

	h.apiInit().
		Get("/json/string").
		Header("Accept", "application/json").
		Expect(t).
		Status(http.StatusOK).
		Body("{\"baz\":{\"@value\":{\"1\":{\"@value\":1,\"@type\":\"Float\"},\"2\":{\"@value\":2,\"@type\":\"Float\"}},\"@type\":\"Vars\"},\"foo\":{\"@value\":\"bar\",\"@type\":\"String\"}}").
		End()
}

```



## Overview

This is a go file.

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: Test_postfilter_string_json

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

