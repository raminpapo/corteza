# basic.go

## File Metadata
- **Path**: `server/pkg/http/auth/basic.go`
- **Size**: 600 bytes
- **Language**: go
- **Lines**: 40

## Source Code

```go
package auth

import (
	"context"
	"encoding/base64"
	"fmt"
)

type (
	ServicerBasic struct {
		user string
		pass string
	}

	BasicParams struct {
		User string
		Pass string
	}
)

func NewBasic(p BasicParams) (s ServicerBasic, err error) {
	if p.User == "" {
		err = fmt.Errorf("invalid param username")
		return
	}

	if p.Pass == "" {
		err = fmt.Errorf("invalid param password")
		return
	}

	s = ServicerBasic{user: p.User, pass: p.Pass}

	return
}

func (s ServicerBasic) Do(ctx context.Context) string {
	auth := s.user + ":" + s.pass
	return base64.StdEncoding.EncodeToString([]byte(auth))
}

```



## Overview

This is a go file.

This file contains 40 lines of go code.

## Detailed Analysis

**Functions**: NewBasic, Do

## Related Files

- Test: [basic_test.go](./basic_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

