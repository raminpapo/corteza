# auth.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/system/types/auth.go`
- **Size**: 147 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package types

import "github.com/markbates/goth"

type (
	AuthProvider struct {
		Provider string
	}

	ExternalAuthUser struct {
		goth.User
	}
)

```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

