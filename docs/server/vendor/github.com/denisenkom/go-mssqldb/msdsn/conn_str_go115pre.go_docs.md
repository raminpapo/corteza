# conn_str_go115pre.go

## File Metadata
- **Path**: `server/vendor/github.com/denisenkom/go-mssqldb/msdsn/conn_str_go115pre.go`
- **Size**: 280 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
//go:build !go1.15
// +build !go1.15

package msdsn

import "crypto/tls"

func setupTLSCommonName(config *tls.Config, pem []byte) error {
	// Prior to Go 1.15, the TLS allowed ":" when checking the hostname.
	// See https://golang.org/issue/40748 for details.
	return skipSetup
}

```



## Overview

go:build !go1.15
+build !go1.15

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: setupTLSCommonName

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

