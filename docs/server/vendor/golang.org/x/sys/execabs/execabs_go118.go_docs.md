# execabs_go118.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/execabs/execabs_go118.go`
- **Size**: 331 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
// Copyright 2022 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !go1.19

package execabs

import "os/exec"

func isGo119ErrDot(err error) bool {
	return false
}

func isGo119ErrFieldSet(cmd *exec.Cmd) bool {
	return false
}

```



## Overview

Copyright 2022 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !go1.19

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: isGo119ErrDot, isGo119ErrFieldSet

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

