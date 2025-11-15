# sqlgen.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/sqlgen/sqlgen.go`
- **Size**: 362 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
package sqlgen

import "time"

var timeLocation = time.UTC

// Set the location to use when interpolating time.Time instances. See https://golang.org/pkg/time/#LoadLocation
// NOTE: This has no effect when using prepared statements.
func SetTimeLocation(loc *time.Location) {
	timeLocation = loc
}

func GetTimeLocation() *time.Location {
	return timeLocation
}

```



## Overview

This is a go file.

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: SetTimeLocation, GetTimeLocation

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

