# timeout.go

## File Metadata
- **Path**: `server/vendor/google.golang.org/appengine/timeout.go`
- **Size**: 448 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
// Copyright 2013 Google Inc. All rights reserved.
// Use of this source code is governed by the Apache 2.0
// license that can be found in the LICENSE file.

package appengine

import "context"

// IsTimeoutError reports whether err is a timeout error.
func IsTimeoutError(err error) bool {
	if err == context.DeadlineExceeded {
		return true
	}
	if t, ok := err.(interface {
		IsTimeout() bool
	}); ok {
		return t.IsTimeout()
	}
	return false
}

```



## Overview

Copyright 2013 Google Inc. All rights reserved.
Use of this source code is governed by the Apache 2.0
license that can be found in the LICENSE file.
IsTimeoutError reports whether err is a timeout error.

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: IsTimeoutError

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

