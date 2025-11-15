# assertion_compare_can_convert.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/stretchr/testify/assert/assertion_compare_can_convert.go`
- **Size**: 403 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
//go:build go1.17
// +build go1.17

// TODO: once support for Go 1.16 is dropped, this file can be
//       merged/removed with assertion_compare_go1.17_test.go and
//       assertion_compare_legacy.go

package assert

import "reflect"

// Wrapper around reflect.Value.CanConvert, for compatibility
// reasons.
func canConvert(value reflect.Value, to reflect.Type) bool {
	return value.CanConvert(to)
}

```



## Overview

go:build go1.17
+build go1.17
TODO: once support for Go 1.16 is dropped, this file can be
merged/removed with assertion_compare_go1.17_test.go and
assertion_compare_legacy.go
Wrapper around reflect.Value.CanConvert, for compatibility
reasons.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: canConvert

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

