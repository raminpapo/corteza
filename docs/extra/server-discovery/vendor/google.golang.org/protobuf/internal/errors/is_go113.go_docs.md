# is_go113.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/protobuf/internal/errors/is_go113.go`
- **Size**: 315 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
// Copyright 2020 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build go1.13
// +build go1.13

package errors

import "errors"

// Is is errors.Is.
func Is(err, target error) bool { return errors.Is(err, target) }

```



## Overview

Copyright 2020 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build go1.13
+build go1.13
Is is errors.Is.

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: Is

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

