# authorize.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/go-oauth2/oauth2/v4/generates/authorize.go`
- **Size**: 838 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package generates

import (
	"bytes"
	"context"
	"encoding/base64"
	"strings"

	"github.com/go-oauth2/oauth2/v4"
	"github.com/google/uuid"
)

// NewAuthorizeGenerate create to generate the authorize code instance
func NewAuthorizeGenerate() *AuthorizeGenerate {
	return &AuthorizeGenerate{}
}

// AuthorizeGenerate generate the authorize code
type AuthorizeGenerate struct{}

// Token based on the UUID generated token
func (ag *AuthorizeGenerate) Token(ctx context.Context, data *oauth2.GenerateBasic) (string, error) {
	buf := bytes.NewBufferString(data.Client.GetID())
	buf.WriteString(data.UserID)
	token := uuid.NewMD5(uuid.Must(uuid.NewRandom()), buf.Bytes())
	code := base64.URLEncoding.EncodeToString([]byte(token.String()))
	code = strings.ToUpper(strings.TrimRight(code, "="))

	return code, nil
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Types**: AuthorizeGenerate

**Functions**: NewAuthorizeGenerate, Token

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

