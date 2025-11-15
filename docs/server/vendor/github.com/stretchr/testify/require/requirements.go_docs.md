# requirements.go

## File Metadata
- **Path**: `server/vendor/github.com/stretchr/testify/require/requirements.go`
- **Size**: 1,131 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package require

// TestingT is an interface wrapper around *testing.T
type TestingT interface {
	Errorf(format string, args ...interface{})
	FailNow()
}

type tHelper interface {
	Helper()
}

// ComparisonAssertionFunc is a common function prototype when comparing two values.  Can be useful
// for table driven tests.
type ComparisonAssertionFunc func(TestingT, interface{}, interface{}, ...interface{})

// ValueAssertionFunc is a common function prototype when validating a single value.  Can be useful
// for table driven tests.
type ValueAssertionFunc func(TestingT, interface{}, ...interface{})

// BoolAssertionFunc is a common function prototype when validating a bool value.  Can be useful
// for table driven tests.
type BoolAssertionFunc func(TestingT, bool, ...interface{})

// ErrorAssertionFunc is a common function prototype when validating an error value.  Can be useful
// for table driven tests.
type ErrorAssertionFunc func(TestingT, error, ...interface{})

//go:generate sh -c "cd ../_codegen && go build && cd - && ../_codegen/_codegen -output-package=require -template=require.go.tmpl -include-format-funcs"

```



## Overview

TestingT is an interface wrapper around *testing.T

This file contains 29 lines of go code.

## Detailed Analysis

**Types**: TestingT, tHelper, when, ComparisonAssertionFunc, when, ValueAssertionFunc, when, BoolAssertionFunc, when, ErrorAssertionFunc

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

