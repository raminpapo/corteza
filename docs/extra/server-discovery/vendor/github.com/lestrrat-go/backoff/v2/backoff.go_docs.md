# backoff.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/backoff/v2/backoff.go`
- **Size**: 677 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
package backoff

// Null creates a new NullPolicy object
func Null() Policy {
	return NewNull()
}

// Constant creates a new ConstantPolicy object
func Constant(options ...Option) Policy {
	return NewConstantPolicy(options...)
}

// Constant creates a new ExponentialPolicy object
func Exponential(options ...ExponentialOption) Policy {
	return NewExponentialPolicy(options...)
}

// Continue is a convenience function to check when we can fire
// the next invocation of the desired backoff code
//
// for backoff.Continue(c) {
//  ... your code ...
// }
func Continue(c Controller) bool {
	select {
	case <-c.Done():
		return false
	case _, ok := <-c.Next():
		return ok
	}
}

```



## Overview

Null creates a new NullPolicy object

This file contains 31 lines of go code.

## Detailed Analysis

**Functions**: Null, Constant, Exponential, Continue

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

