# mime.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/internal/helpers/mime.go`
- **Size**: 906 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
package helpers

import "strings"

var builtinTypesLower = map[string]string{
	".css":  "text/css; charset=utf-8",
	".gif":  "image/gif",
	".htm":  "text/html; charset=utf-8",
	".html": "text/html; charset=utf-8",
	".jpeg": "image/jpeg",
	".jpg":  "image/jpeg",
	".js":   "text/javascript; charset=utf-8",
	".json": "application/json",
	".mjs":  "text/javascript; charset=utf-8",
	".pdf":  "application/pdf",
	".png":  "image/png",
	".svg":  "image/svg+xml",
	".wasm": "application/wasm",
	".webp": "image/webp",
	".xml":  "text/xml; charset=utf-8",
}

// This is used instead of Go's built-in "mime.TypeByExtension" function because
// that function is broken on Windows: https://github.com/golang/go/issues/32350.
func MimeTypeByExtension(ext string) string {
	contentType := builtinTypesLower[ext]
	if contentType == "" {
		contentType = builtinTypesLower[strings.ToLower(ext)]
	}
	return contentType
}

```



## Overview

This is a go file.

This file contains 31 lines of go code.

## Detailed Analysis

**Functions**: MimeTypeByExtension

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

