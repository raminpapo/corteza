# forward_requirements.go

## File Metadata
- **Path**: `server/vendor/github.com/stretchr/testify/require/forward_requirements.go`
- **Size**: 428 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package require

// Assertions provides assertion methods around the
// TestingT interface.
type Assertions struct {
	t TestingT
}

// New makes a new Assertions object for the specified TestingT.
func New(t TestingT) *Assertions {
	return &Assertions{
		t: t,
	}
}

//go:generate sh -c "cd ../_codegen && go build && cd - && ../_codegen/_codegen -output-package=require -template=require_forward.go.tmpl -include-format-funcs"

```



## Overview

Assertions provides assertion methods around the
TestingT interface.

This file contains 16 lines of go code.

## Detailed Analysis

**Types**: Assertions

**Functions**: New

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

