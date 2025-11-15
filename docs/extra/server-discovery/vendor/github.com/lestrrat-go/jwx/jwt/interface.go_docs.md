# interface.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/jwt/interface.go`
- **Size**: 367 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package jwt

import (
	"github.com/lestrrat-go/iter/mapiter"
	"github.com/lestrrat-go/jwx/internal/iter"
	"github.com/lestrrat-go/jwx/internal/json"
)

type ClaimPair = mapiter.Pair
type Iterator = mapiter.Iterator
type Visitor = iter.MapVisitor
type VisitorFunc = iter.MapVisitorFunc
type DecodeCtx = json.DecodeCtx
type TokenWithDecodeCtx = json.DecodeCtxContainer

```



## Overview

This is a go file.

This file contains 14 lines of go code.

## Detailed Analysis

**Types**: ClaimPair, Iterator, Visitor, VisitorFunc, DecodeCtx, TokenWithDecodeCtx

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

