# ssl_windows.go

## File Metadata
- **Path**: `server/vendor/github.com/lib/pq/ssl_windows.go`
- **Size**: 286 bytes
- **Language**: go
- **Lines**: 10

## Source Code

```go
//go:build windows
// +build windows

package pq

// sslKeyPermissions checks the permissions on user-supplied ssl key files.
// The key file should have very little access.
//
// libpq does not check key file permissions on Windows.
func sslKeyPermissions(string) error { return nil }

```



## Overview

go:build windows
+build windows
sslKeyPermissions checks the permissions on user-supplied ssl key files.
The key file should have very little access.

libpq does not check key file permissions on Windows.

This file contains 10 lines of go code.

## Detailed Analysis

**Functions**: sslKeyPermissions

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

