# client_appengine.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/golang.org/x/oauth2/internal/client_appengine.go`
- **Size**: 302 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build appengine

package internal

import "google.golang.org/appengine/urlfetch"

func init() {
	appengineClientHook = urlfetch.Client
}

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build appengine

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

