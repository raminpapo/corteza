# usage.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/jwk/usage.go`
- **Size**: 607 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package jwk

import "github.com/pkg/errors"

func (k KeyUsageType) String() string {
	return string(k)
}

func (k *KeyUsageType) Accept(v interface{}) error {
	switch v := v.(type) {
	case KeyUsageType:
		switch v {
		case ForSignature, ForEncryption:
			*k = v
			return nil
		default:
			return errors.Errorf("invalid key usage type %s", v)
		}
	case string:
		switch v {
		case ForSignature.String(), ForEncryption.String():
			*k = KeyUsageType(v)
			return nil
		default:
			return errors.Errorf("invalid key usage type %s", v)
		}
	}

	return errors.Errorf("invalid value for key usage type %s", v)
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: String, Accept

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

