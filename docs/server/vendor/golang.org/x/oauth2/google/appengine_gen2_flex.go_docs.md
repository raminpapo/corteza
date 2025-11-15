# appengine_gen2_flex.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/oauth2/google/appengine_gen2_flex.go`
- **Size**: 819 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !appengine

// This file applies to App Engine second generation runtimes (>= Go 1.11) and App Engine flexible.

package google

import (
	"context"
	"log"
	"sync"

	"golang.org/x/oauth2"
)

var logOnce sync.Once // only spam about deprecation once

// See comment on AppEngineTokenSource in appengine.go.
func appEngineTokenSource(ctx context.Context, scope ...string) oauth2.TokenSource {
	logOnce.Do(func() {
		log.Print("google: AppEngineTokenSource is deprecated on App Engine standard second generation runtimes (>= Go 1.11) and App Engine flexible. Please use DefaultTokenSource or ComputeTokenSource.")
	})
	return ComputeTokenSource("")
}

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !appengine
This file applies to App Engine second generation runtimes (>= Go 1.11) and App Engine flexible.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: appEngineTokenSource

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

