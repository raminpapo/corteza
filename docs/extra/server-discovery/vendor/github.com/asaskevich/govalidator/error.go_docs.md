# error.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/asaskevich/govalidator/error.go`
- **Size**: 937 bytes
- **Language**: go
- **Lines**: 47

## Source Code

```go
package govalidator

import (
	"sort"
	"strings"
)

// Errors is an array of multiple errors and conforms to the error interface.
type Errors []error

// Errors returns itself.
func (es Errors) Errors() []error {
	return es
}

func (es Errors) Error() string {
	var errs []string
	for _, e := range es {
		errs = append(errs, e.Error())
	}
	sort.Strings(errs)
	return strings.Join(errs, ";")
}

// Error encapsulates a name, an error and whether there's a custom error message or not.
type Error struct {
	Name                     string
	Err                      error
	CustomErrorMessageExists bool

	// Validator indicates the name of the validator that failed
	Validator string
	Path      []string
}

func (e Error) Error() string {
	if e.CustomErrorMessageExists {
		return e.Err.Error()
	}

	errName := e.Name
	if len(e.Path) > 0 {
		errName = strings.Join(append(e.Path, e.Name), ".")
	}

	return errName + ": " + e.Err.Error()
}

```



## Overview

This is a go file.

This file contains 47 lines of go code.

## Detailed Analysis

**Types**: Errors, Error

**Functions**: Errors, Error, Error

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

