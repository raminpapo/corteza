# http_test.go

## File Metadata
- **Path**: `server/pkg/errors/http_test.go`
- **Size**: 2,301 bytes
- **Language**: go
- **Lines**: 90

## Source Code

```go
package errors

import (
	"bytes"
	"context"
	"fmt"
	"os"
	"syscall"
	"testing"

	"github.com/stretchr/testify/require"
)

func Example_writeHttpPlain() {
	writeHttpPlain(os.Stdout, fmt.Errorf("dummy error"), true)

	// Output:
	// Error: dummy error
}

func Example_writeHttpJSON() {
	writeHttpJSON(context.Background(), os.Stdout, fmt.Errorf("dummy error"), true)

	// Output:
	// {"error":{"message":"dummy error"}}
}

func Example_writeHttpJSON_clientAbortedConnectionReset() {
	writeHttpJSON(context.Background(), os.Stdout, syscall.ECONNRESET, true)

	// Output:
}

func Example_writeHttpPlain_clientAbortedConnectionReset() {
	writeHttpPlain(os.Stdout, syscall.ECONNRESET, true)

	// Output:
}

func Example_writeHttpJSON_clientAbortedConnectionPipe() {
	writeHttpJSON(context.Background(), os.Stdout, syscall.EPIPE, true)

	// Output:
}

func Example_writeHttpPlain_clientAbortedConnectionPipe() {
	writeHttpPlain(os.Stdout, syscall.EPIPE, true)

	// Output:
}

func Example_writeHttpPlain_masked() {
	err := New(0, "dummy error", Meta("a", "b"), Meta(&Error{}, "nope"))
	err.stack = nil // will not test the stack as file path & line numbers might change
	writeHttpPlain(os.Stdout, err, true)
	// Output:
	// Error: dummy error
}

func Example_writeHttpPlain_unmasked() {
	err := New(0, "dummy error", Meta("a", "b"), Meta(&Error{}, "nope"))
	err.stack = nil // will not test the stack as file path & line numbers might change
	writeHttpPlain(os.Stdout, err, false)
	// Output:
	// Error: dummy error
	// --------------------------------------------------------------------------------
	// a: b
	// --------------------------------------------------------------------------------
}

func Test_writeHttpJSON(t *testing.T) {
	var (
		err = New(0, "dummy error", Meta("meta", "meta"))
		buf = bytes.NewBuffer(nil)
		req = require.New(t)
	)

	buf.Truncate(0)
	writeHttpJSON(context.Background(), buf, err, false)
	req.Contains(buf.String(), "dummy error")
	req.Contains(buf.String(), "meta")
	req.Contains(buf.String(), "stack")

	// when errors are masked (production env) we do not add meta or stack
	buf.Truncate(0)
	writeHttpJSON(context.Background(), buf, err, true)
	req.Contains(buf.String(), "dummy error")
	req.NotContains(buf.String(), "meta")
	req.NotContains(buf.String(), "stack")
}

```



## Overview

This is a go file.

This file contains 90 lines of go code.

## Detailed Analysis

**Functions**: Example_writeHttpPlain, Example_writeHttpJSON, Example_writeHttpJSON_clientAbortedConnectionReset, Example_writeHttpPlain_clientAbortedConnectionReset, Example_writeHttpJSON_clientAbortedConnectionPipe, Example_writeHttpPlain_clientAbortedConnectionPipe, Example_writeHttpPlain_masked, Example_writeHttpPlain_unmasked, Test_writeHttpJSON

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

