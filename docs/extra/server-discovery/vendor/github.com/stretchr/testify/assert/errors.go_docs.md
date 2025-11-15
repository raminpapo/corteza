# errors.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/stretchr/testify/assert/errors.go`
- **Size**: 326 bytes
- **Language**: go
- **Lines**: 10

## Source Code

```go
package assert

import (
	"errors"
)

// AnError is an error instance useful for testing.  If the code does not care
// about error specifics, and only needs to return the error for example, this
// error should be used to make the test code more readable.
var AnError = errors.New("assert.AnError general error for testing")

```



## Overview

This is a go file.

This file contains 10 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

