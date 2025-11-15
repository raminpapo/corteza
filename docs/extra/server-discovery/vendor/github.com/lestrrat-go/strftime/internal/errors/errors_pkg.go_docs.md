# errors_pkg.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/strftime/internal/errors/errors_pkg.go`
- **Size**: 327 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
//go:build !strftime_native_errors
// +build !strftime_native_errors

package errors

import "github.com/pkg/errors"

func New(s string) error {
	return errors.New(s)
}

func Errorf(s string, args ...interface{}) error {
	return errors.Errorf(s, args...)
}

func Wrap(err error, s string) error {
	return errors.Wrap(err, s)
}

```



## Overview

go:build !strftime_native_errors
+build !strftime_native_errors

This file contains 18 lines of go code.

## Detailed Analysis

**Functions**: New, Errorf, Wrap

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

