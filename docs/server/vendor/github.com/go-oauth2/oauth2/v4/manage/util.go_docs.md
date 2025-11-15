# util.go

## File Metadata
- **Path**: `server/vendor/github.com/go-oauth2/oauth2/v4/manage/util.go`
- **Size**: 654 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package manage

import (
	"net/url"
	"strings"

	"github.com/go-oauth2/oauth2/v4/errors"
)

type (
	// ValidateURIHandler validates that redirectURI is contained in baseURI
	ValidateURIHandler func(baseURI, redirectURI string) error
)

// DefaultValidateURI validates that redirectURI is contained in baseURI
func DefaultValidateURI(baseURI string, redirectURI string) error {
	base, err := url.Parse(baseURI)
	if err != nil {
		return err
	}

	redirect, err := url.Parse(redirectURI)
	if err != nil {
		return err
	}
	if !strings.HasSuffix(redirect.Host, base.Host) {
		return errors.ErrInvalidRedirectURI
	}
	return nil
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: DefaultValidateURI

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

