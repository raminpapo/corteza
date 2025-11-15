# server.go

## File Metadata
- **Path**: `server/webconsole/server.go`
- **Size**: 515 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package webconsole

import (
	"embed"
	"io/fs"

	"github.com/cortezaproject/corteza/server/pkg/http"
	"github.com/go-chi/chi/v5"
)

var (
	// we need combination of go:embed dist/* and .placeholder
	// file inside. If only dist (w/o) wildcard is used,
	// dot-file (.placeholder) will be ignored

	//go:embed dist/*
	assets embed.FS
)

func Mount(r chi.Router) error {
	assets, err := fs.Sub(assets, "dist")
	if err != nil {
		panic(err)
	}

	return http.MountSPA(r, "/ui", assets, http.UrlPrefix("/console/ui"))
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: Mount

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

