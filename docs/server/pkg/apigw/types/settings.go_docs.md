# settings.go

## File Metadata
- **Path**: `server/pkg/apigw/types/settings.go`
- **Size**: 204 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
package types

type (
	Settings struct {
		Enabled         bool
		ProfilerGlobal  bool
		ProfilerEnabled bool
	}

	AddSettings func(s Setter)

	Setter interface {
		UpdateSettings(st ...AddSettings)
	}
)

```



## Overview

This is a go file.

This file contains 15 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

