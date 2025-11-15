# waitFor.go

## File Metadata
- **Path**: `extra/server-discovery/pkg/options/waitFor.go`
- **Size**: 623 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
package options

import (
	"time"
)

type (
	WaitForOpt struct {
		Delay      time.Duration `env:"WAIT_FOR"`
		StatusPage bool          `env:"WAIT_FOR_STATUS_PAGE"`
	}
)

// WaitFor initializes and returns a WaitForOpt with default values
func WaitFor() (o *WaitForOpt) {
	o = &WaitForOpt{
		Delay:      0,
		StatusPage: true,
	}

	fill(o)

	// Function that allows access to custom logic inside the parent function.
	// The custom logic in the other file should be like:
	// func (o *WaitFor) Defaults() {...}
	func(o interface{}) {
		if def, ok := o.(interface{ Defaults() }); ok {
			def.Defaults()
		}
	}(o)

	return
}

```



## Overview

This is a go file.

This file contains 33 lines of go code.

## Detailed Analysis

**Functions**: WaitFor, Defaults

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

