# saml_test.go

## File Metadata
- **Path**: `server/auth/saml/saml_test.go`
- **Size**: 767 bytes
- **Language**: go
- **Lines**: 46

## Source Code

```go
package saml

import (
	"testing"

	"github.com/stretchr/testify/require"
)

func Test_TemplateProvider(t *testing.T) {
	var (
		tcc = []struct {
			name   string
			url    string
			expect templateProvider
		}{
			{
				name: "Default SAML provider",
				url:  "http://example.tld",
				expect: templateProvider{
					Label:  "Default SAML provider",
					Handle: "saml/init",
					Icon:   "key",
				},
			},
			{
				name: "",
				url:  "http://example.tld",
				expect: templateProvider{
					Label:  "http://example.tld",
					Handle: "saml/init",
					Icon:   "key",
				},
			},
		}
	)

	for _, tc := range tcc {
		t.Run(tc.name, func(t *testing.T) {
			var (
				req = require.New(t)
			)

			req.Equal(tc.expect, TemplateProvider(tc.url, tc.name))
		})
	}
}

```



## Overview

This is a go file.

This file contains 46 lines of go code.

## Detailed Analysis

**Functions**: Test_TemplateProvider

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

