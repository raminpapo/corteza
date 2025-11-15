# sockcmsg_dragonfly.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/sockcmsg_dragonfly.go`
- **Size**: 544 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
// Copyright 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

package unix

// Round the length of a raw sockaddr up to align it properly.
func cmsgAlignOf(salen int) int {
	salign := SizeofPtr
	if SizeofPtr == 8 && !supportsABI(_dragonflyABIChangeVersion) {
		// 64-bit Dragonfly before the September 2019 ABI changes still requires
		// 32-bit aligned access to network subsystem.
		salign = 4
	}
	return (salen + salign - 1) & ^(salign - 1)
}

```



## Overview

Copyright 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
Round the length of a raw sockaddr up to align it properly.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: cmsgAlignOf

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

