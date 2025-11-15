# secp2561k.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/jwa/secp2561k.go`
- **Size**: 230 bytes
- **Language**: go
- **Lines**: 10

## Source Code

```go
// +build jwx_es256k

package jwa

// This constant is only available if compiled with jwx_es256k build tag
const Secp256k1 EllipticCurveAlgorithm = "secp256k1"

func init() {
	allEllipticCurveAlgorithms[Secp256k1] = struct{}{}
}

```



## Overview

+build jwx_es256k
This constant is only available if compiled with jwx_es256k build tag

This file contains 10 lines of go code.

## Detailed Analysis

**Functions**: init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

