# interface.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/jwe/internal/content_crypt/interface.go`
- **Size**: 468 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
package content_crypt //nolint:golint

import (
	"github.com/lestrrat-go/jwx/jwa"
	"github.com/lestrrat-go/jwx/jwe/internal/cipher"
)

// Generic encrypts a message by applying all the necessary
// modifications to the keys and the contents
type Generic struct {
	alg     jwa.ContentEncryptionAlgorithm
	keysize int
	tagsize int
	cipher  cipher.ContentCipher
}

type Cipher interface {
	Decrypt([]byte, []byte, []byte, []byte, []byte) ([]byte, error)
	KeySize() int
}

```



## Overview

This is a go file.

This file contains 20 lines of go code.

## Detailed Analysis

**Types**: Generic, Cipher

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

