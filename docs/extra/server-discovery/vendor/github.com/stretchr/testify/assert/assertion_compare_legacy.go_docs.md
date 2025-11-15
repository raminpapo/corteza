# assertion_compare_legacy.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/stretchr/testify/assert/assertion_compare_legacy.go`
- **Size**: 399 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
//go:build !go1.17
// +build !go1.17

// TODO: once support for Go 1.16 is dropped, this file can be
//       merged/removed with assertion_compare_go1.17_test.go and
//       assertion_compare_can_convert.go

package assert

import "reflect"

// Older versions of Go does not have the reflect.Value.CanConvert
// method.
func canConvert(value reflect.Value, to reflect.Type) bool {
	return false
}

```



## Overview

go:build !go1.17
+build !go1.17
TODO: once support for Go 1.16 is dropped, this file can be
merged/removed with assertion_compare_go1.17_test.go and
assertion_compare_can_convert.go
Older versions of Go does not have the reflect.Value.CanConvert
method.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: canConvert

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

