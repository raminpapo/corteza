# signer.go

## File Metadata
- **Path**: `server/pkg/auth/signer.go`
- **Size**: 798 bytes
- **Language**: go
- **Lines**: 48

## Source Code

```go
package auth

import (
	"crypto/hmac"
	"crypto/sha1"
	"encoding/hex"
	"fmt"
)

type (
	hmacSigner struct {
		secret []byte
	}
)

const (
	hmacSumStringLength = 40
)

var (
	DefaultSigner Signer
)

func SetupSigner(secret string) (err error) {
	DefaultSigner = HmacSigner(secret)
	return
}

func HmacSigner(secret string) *hmacSigner {
	return &hmacSigner{
		secret: []byte(secret),
	}
}

func (s hmacSigner) Sign(userID uint64, pp ...interface{}) string {
	h := hmac.New(sha1.New, s.secret)
	fmt.Fprintf(h, "%d ", userID)

	for _, part := range pp {
		fmt.Fprintf(h, "%v ", part)
	}

	return hex.EncodeToString(h.Sum(nil))
}

func (s hmacSigner) Verify(signature string, userID uint64, pp ...interface{}) bool {
	return len(signature) == hmacSumStringLength && signature == s.Sign(userID, pp...)
}

```



## Overview

This is a go file.

This file contains 48 lines of go code.

## Detailed Analysis

**Functions**: SetupSigner, HmacSigner, Sign, Verify

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

