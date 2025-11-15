# appengine_vm.go

## File Metadata
- **Path**: `server/vendor/google.golang.org/appengine/appengine_vm.go`
- **Size**: 496 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
// Copyright 2015 Google Inc. All rights reserved.
// Use of this source code is governed by the Apache 2.0
// license that can be found in the LICENSE file.

//go:build !appengine
// +build !appengine

package appengine

import (
	"context"
)

// BackgroundContext returns a context not associated with a request.
//
// Deprecated: App Engine no longer has a special background context.
// Just use context.Background().
func BackgroundContext() context.Context {
	return context.Background()
}

```



## Overview

Copyright 2015 Google Inc. All rights reserved.
Use of this source code is governed by the Apache 2.0
license that can be found in the LICENSE file.
go:build !appengine
+build !appengine

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: BackgroundContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

