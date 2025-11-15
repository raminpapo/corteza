# error.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/internal/errors/error.go`
- **Size**: 366 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package errors

import "fmt"

type Error struct {
	err string
}

func New(message string, args ...interface{}) error {
	return Error{err: "goqu: " + fmt.Sprintf(message, args...)}
}

func NewEncodeError(t interface{}) error {
	return Error{err: "goqu_encode_error: " + fmt.Sprintf("Unable to encode value %+v", t)}
}

func (e Error) Error() string {
	return e.err
}

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Types**: Error

**Functions**: New, NewEncodeError, Error

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

