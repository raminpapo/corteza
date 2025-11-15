# option.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/option/option.go`
- **Size**: 723 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
package option

import "fmt"

// Interface defines the minimum interface that an option must fulfill
type Interface interface {
	// Ident returns the "identity" of this option, a unique identifier that
	// can be used to differentiate between options
	Ident() interface{}

	// Value returns the corresponding value.
	Value() interface{}
}

type pair struct {
	ident interface{}
	value interface{}
}

// New creates a new Option
func New(ident, value interface{}) Interface {
	return &pair{
		ident: ident,
		value: value,
	}
}

func (p *pair) Ident() interface{} {
	return p.ident
}

func (p *pair) Value() interface{} {
	return p.value
}

func (p *pair) String() string {
	return fmt.Sprintf(`%v(%v)`, p.ident, p.value)
}

```



## Overview

Interface defines the minimum interface that an option must fulfill

This file contains 38 lines of go code.

## Detailed Analysis

**Types**: Interface, pair

**Functions**: New, Ident, Value, String

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

