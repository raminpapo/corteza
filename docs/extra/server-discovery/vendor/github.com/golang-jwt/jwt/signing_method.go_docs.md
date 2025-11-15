# signing_method.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/golang-jwt/jwt/signing_method.go`
- **Size**: 1,117 bytes
- **Language**: go
- **Lines**: 35

## Source Code

```go
package jwt

import (
	"sync"
)

var signingMethods = map[string]func() SigningMethod{}
var signingMethodLock = new(sync.RWMutex)

// Implement SigningMethod to add new methods for signing or verifying tokens.
type SigningMethod interface {
	Verify(signingString, signature string, key interface{}) error // Returns nil if signature is valid
	Sign(signingString string, key interface{}) (string, error)    // Returns encoded signature or error
	Alg() string                                                   // returns the alg identifier for this method (example: 'HS256')
}

// Register the "alg" name and a factory function for signing method.
// This is typically done during init() in the method's implementation
func RegisterSigningMethod(alg string, f func() SigningMethod) {
	signingMethodLock.Lock()
	defer signingMethodLock.Unlock()

	signingMethods[alg] = f
}

// Get a signing method from an "alg" string
func GetSigningMethod(alg string) (method SigningMethod) {
	signingMethodLock.RLock()
	defer signingMethodLock.RUnlock()

	if methodF, ok := signingMethods[alg]; ok {
		method = methodF()
	}
	return
}

```



## Overview

This is a go file.

This file contains 35 lines of go code.

## Detailed Analysis

**Types**: SigningMethod

**Functions**: RegisterSigningMethod, GetSigningMethod

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

