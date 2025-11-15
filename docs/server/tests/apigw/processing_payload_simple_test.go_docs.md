# processing_payload_simple_test.go

## File Metadata
- **Path**: `server/tests/apigw/processing_payload_simple_test.go`
- **Size**: 274 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
package apigw

import (
	"net/http"
	"testing"
)

func Test_processor_payload_simple(t *testing.T) {
	var (
		_, h, _ = setupScenario(t)
	)

	h.apiInit().
		Get("/test").
		Header("Accept", "application/json").
		Expect(t).
		Status(http.StatusOK).
		Body("60").
		End()

}

```



## Overview

This is a go file.

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: Test_processor_payload_simple

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

