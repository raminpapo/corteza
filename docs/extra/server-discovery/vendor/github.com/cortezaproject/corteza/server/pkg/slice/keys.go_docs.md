# keys.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/slice/keys.go`
- **Size**: 447 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package slice

import (
	"reflect"
	"sort"

	"github.com/spf13/cast"
)

// Keys returns sorted map keys
//
// If input is not a map it will return an empty slice
func Keys(m interface{}) (kk []string) {
	v := reflect.ValueOf(m)
	if v.Kind() == reflect.Map {
		kk = make([]string, 0, v.Len())
		for _, kval := range v.MapKeys() {
			if k := cast.ToString(kval.Interface()); k != "" {
				kk = append(kk, k)
			}
		}
	}

	sort.Strings(kk)
	return
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: Keys

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

