# user_other.go

## File Metadata
- **Path**: `server/vendor/github.com/lib/pq/user_other.go`
- **Size**: 234 bytes
- **Language**: go
- **Lines**: 10

## Source Code

```go
// Package pq is a pure Go Postgres driver for the database/sql package.

//go:build js || android || hurd || zos
// +build js android hurd zos

package pq

func userCurrent() (string, error) {
	return "", ErrCouldNotDetectUsername
}

```



## Overview

Package pq is a pure Go Postgres driver for the database/sql package.
go:build js || android || hurd || zos
+build js android hurd zos

This file contains 10 lines of go code.

## Detailed Analysis

**Functions**: userCurrent

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

