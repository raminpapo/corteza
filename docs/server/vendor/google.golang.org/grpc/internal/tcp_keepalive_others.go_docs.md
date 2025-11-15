# tcp_keepalive_others.go

## File Metadata
- **Path**: `server/vendor/google.golang.org/grpc/internal/tcp_keepalive_others.go`
- **Size**: 820 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
//go:build !unix && !windows

/*
 * Copyright 2023 gRPC authors.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

package internal

import (
	"net"
)

// NetDialerWithTCPKeepalive returns a vanilla net.Dialer on non-unix platforms.
func NetDialerWithTCPKeepalive() *net.Dialer {
	return &net.Dialer{}
}

```



## Overview

go:build !unix && !windows


This file contains 29 lines of go code.

## Detailed Analysis

**Functions**: NetDialerWithTCPKeepalive

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

