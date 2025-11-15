# interfaces.go

## File Metadata
- **Path**: `extra/server-discovery/pkg/auth/interfaces.go`
- **Size**: 655 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package auth

type (
	Identifiable interface {
		Identity() uint64
		Roles() []uint64
		Valid() bool
		String() string
	}

	//TokenGenerator interface {
	//	Encode(i Identifiable, clientID uint64, scope ...string) (token []byte, err error)
	//	Generate(ctx context.Context, i Identifiable, clientID uint64, scope ...string) (token []byte, err error)
	//}

	//TokenHandler interface {
	//	TokenGenerator
	//	HttpVerifier() func(http.Handler) http.Handler
	//	HttpAuthenticator() func(http.Handler) http.Handler
	//}

	Signer interface {
		Sign(userID uint64, pp ...interface{}) string
		Verify(signature string, userID uint64, pp ...interface{}) bool
	}
)

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

