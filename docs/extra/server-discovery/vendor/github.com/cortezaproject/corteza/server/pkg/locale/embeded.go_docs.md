# embeded.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/locale/embeded.go`
- **Size**: 408 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
package locale

// /////////////////////////////////////////////////////////////////////////////
// This helps us import translations into corteza-server as a module
// dependency

import (
	"embed"
	"io/fs"
)

//go:embed src/*
var languages embed.FS

// LoadEmbedded returns embedded translation files
// as a virtual filesystem
func LoadEmbedded() fs.FS {
	sub, _ := fs.Sub(languages, "src")
	return sub
}

```



## Overview


This helps us import translations into corteza-server as a module
dependency

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: LoadEmbedded

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

