# tls_handshake_116.go

## File Metadata
- **Path**: `server/vendor/github.com/gorilla/websocket/tls_handshake_116.go`
- **Size**: 367 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
//go:build !go1.17
// +build !go1.17

package websocket

import (
	"context"
	"crypto/tls"
)

func doHandshake(ctx context.Context, tlsConn *tls.Conn, cfg *tls.Config) error {
	if err := tlsConn.Handshake(); err != nil {
		return err
	}
	if !cfg.InsecureSkipVerify {
		if err := tlsConn.VerifyHostname(cfg.ServerName); err != nil {
			return err
		}
	}
	return nil
}

```



## Overview

go:build !go1.17
+build !go1.17

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: doHandshake

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

