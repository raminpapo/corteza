# endpoint_legacy.go

## File Metadata
- **Path**: `server/vendor/github.com/markbates/goth/providers/google/endpoint_legacy.go`
- **Size**: 278 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
//go:build !go1.9
// +build !go1.9

package google

import (
	"golang.org/x/oauth2"
)

// Endpoint is Google's OAuth 2.0 endpoint.
var Endpoint = oauth2.Endpoint{
	AuthURL:  "https://accounts.google.com/o/oauth2/auth",
	TokenURL: "https://accounts.google.com/o/oauth2/token",
}

```



## Overview

go:build !go1.9
+build !go1.9

This file contains 14 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

