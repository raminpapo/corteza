# errors.go

## File Metadata
- **Path**: `server/store/errors.go`
- **Size**: 674 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package store

import "github.com/cortezaproject/corteza/server/pkg/errors"

type (
	// ErrorHandler
	// each implementation can have internal error handler that can translate
	// impl. specific errors like transaction
	ErrorHandler func(error) error
)

var (
	ErrNotFound  = errors.Plain(errors.KindNotFound, "not found")
	ErrNotUnique = errors.Plain(errors.KindDuplicateData, "not unique")
)

func HandleError(err error, h ErrorHandler) error {
	if err == nil {
		return nil
	}

	if h != nil {
		err = h(err)
	}

	if _, wrapped := err.(*errors.Error); wrapped {
		return err
	}

	return errors.
		Store("store error: %v", err).
		Apply(errors.StackSkip(1)).
		Wrap(err)
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: HandleError

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

