# network.go

## File Metadata
- **Path**: `server/vendor/github.com/Masterminds/sprig/network.go`
- **Size**: 214 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
package sprig

import (
	"math/rand"
	"net"
)

func getHostByName(name string) string {
	addrs, _ := net.LookupHost(name)
	//TODO: add error handing when release v3 cames out
	return addrs[rand.Intn(len(addrs))]
}

```



## Overview

This is a go file.

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: getHostByName

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

