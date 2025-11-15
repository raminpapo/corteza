# symmetric.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/jwk/symmetric.go`
- **Size**: 1,413 bytes
- **Language**: go
- **Lines**: 61

## Source Code

```go
package jwk

import (
	"crypto"
	"fmt"

	"github.com/lestrrat-go/blackmagic"
	"github.com/lestrrat-go/jwx/internal/base64"
	"github.com/pkg/errors"
)

func (k *symmetricKey) FromRaw(rawKey []byte) error {
	k.mu.Lock()
	defer k.mu.Unlock()

	if len(rawKey) == 0 {
		return errors.New(`non-empty []byte key required`)
	}

	k.octets = rawKey

	return nil
}

// Raw returns the octets for this symmetric key.
// Since this is a symmetric key, this just calls Octets
func (k *symmetricKey) Raw(v interface{}) error {
	k.mu.RLock()
	defer k.mu.RUnlock()
	return blackmagic.AssignIfCompatible(v, k.octets)
}

// Thumbprint returns the JWK thumbprint using the indicated
// hashing algorithm, according to RFC 7638
func (k *symmetricKey) Thumbprint(hash crypto.Hash) ([]byte, error) {
	k.mu.RLock()
	defer k.mu.RUnlock()
	var octets []byte
	if err := k.Raw(&octets); err != nil {
		return nil, errors.Wrap(err, `failed to materialize symmetric key`)
	}

	h := hash.New()
	fmt.Fprint(h, `{"k":"`)
	fmt.Fprint(h, base64.EncodeToString(octets))
	fmt.Fprint(h, `","kty":"oct"}`)
	return h.Sum(nil), nil
}

func (k *symmetricKey) PublicKey() (Key, error) {
	newKey := NewSymmetricKey()

	for _, pair := range k.makePairs() {
		//nolint:forcetypeassert
		key := pair.Key.(string)
		if err := newKey.Set(key, pair.Value); err != nil {
			return nil, errors.Wrapf(err, `failed to set field %q`, key)
		}
	}
	return newKey, nil
}

```



## Overview

This is a go file.

This file contains 61 lines of go code.

## Detailed Analysis

**Functions**: FromRaw, Raw, Thumbprint, PublicKey

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

