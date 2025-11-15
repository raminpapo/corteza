# reflect.go

## File Metadata
- **Path**: `server/vendor/github.com/Masterminds/sprig/reflect.go`
- **Size**: 548 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package sprig

import (
	"fmt"
	"reflect"
)

// typeIs returns true if the src is the type named in target.
func typeIs(target string, src interface{}) bool {
	return target == typeOf(src)
}

func typeIsLike(target string, src interface{}) bool {
	t := typeOf(src)
	return target == t || "*"+target == t
}

func typeOf(src interface{}) string {
	return fmt.Sprintf("%T", src)
}

func kindIs(target string, src interface{}) bool {
	return target == kindOf(src)
}

func kindOf(src interface{}) string {
	return reflect.ValueOf(src).Kind().String()
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Types**: named

**Functions**: typeIs, typeIsLike, typeOf, kindIs, kindOf

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

