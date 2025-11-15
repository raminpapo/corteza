# main.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/appengine/internal/main.go`
- **Size**: 311 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
// Copyright 2011 Google Inc. All rights reserved.
// Use of this source code is governed by the Apache 2.0
// license that can be found in the LICENSE file.

//go:build appengine
// +build appengine

package internal

import (
	"appengine_internal"
)

func Main() {
	MainPath = ""
	appengine_internal.Main()
}

```



## Overview

Copyright 2011 Google Inc. All rights reserved.
Use of this source code is governed by the Apache 2.0
license that can be found in the LICENSE file.
go:build appengine
+build appengine

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: Main

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

