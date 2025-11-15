# open_mode_darwin.go

## File Metadata
- **Path**: `server/vendor/github.com/fsnotify/fsnotify/open_mode_darwin.go`
- **Size**: 340 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
// Copyright 2013 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build darwin
// +build darwin

package fsnotify

import "golang.org/x/sys/unix"

// note: this constant is not defined on BSD
const openMode = unix.O_EVTONLY | unix.O_CLOEXEC

```



## Overview

Copyright 2013 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build darwin
+build darwin
note: this constant is not defined on BSD

This file contains 13 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

