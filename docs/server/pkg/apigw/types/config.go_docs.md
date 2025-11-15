# config.go

## File Metadata
- **Path**: `server/pkg/apigw/types/config.go`
- **Size**: 210 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package types

import "time"

type (
	Config struct {
		Enabled bool

		Profiler struct {
			Enabled bool
			Global  bool
		}

		Proxy struct {
			FollowRedirects bool
			OutboundTimeout time.Duration
		}
	}
)

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

