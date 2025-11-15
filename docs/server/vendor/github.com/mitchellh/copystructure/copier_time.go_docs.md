# copier_time.go

## File Metadata
- **Path**: `server/vendor/github.com/mitchellh/copystructure/copier_time.go`
- **Size**: 226 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
package copystructure

import (
	"reflect"
	"time"
)

func init() {
	Copiers[reflect.TypeOf(time.Time{})] = timeCopier
}

func timeCopier(v interface{}) (interface{}, error) {
	// Just... copy it.
	return v.(time.Time), nil
}

```



## Overview

This is a go file.

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: init, timeCopier

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

