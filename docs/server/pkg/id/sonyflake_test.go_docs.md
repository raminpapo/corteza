# sonyflake_test.go

## File Metadata
- **Path**: `server/pkg/id/sonyflake_test.go`
- **Size**: 397 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
package id

import (
	"testing"

	"github.com/cortezaproject/corteza/server/pkg/cli"
)

// goos: darwin
// goarch: arm64
// pkg: github.com/cortezaproject/corteza/server/pkg/id
// BenchmarkGenerator-12    	  162234	     39011 ns/op	       0 B/op	       0 allocs/op
func BenchmarkGenerator(b *testing.B) {
	ctx := cli.Context()
	Init(ctx)

	b.ResetTimer()
	for n := 0; n < b.N; n++ {
		Next()
	}
}

```



## Overview

This is a go file.

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: BenchmarkGenerator

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

