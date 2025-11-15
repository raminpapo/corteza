# saml_gen.go

## File Metadata
- **Path**: `server/vendor/github.com/crewjam/saml/saml_gen.go`
- **Size**: 164 bytes
- **Language**: go
- **Lines**: 3

## Source Code

```go
package saml

//go:generate bash -c "(cat README.md | grep -E -v '^# SAML' | sed 's|^## ||g' | sed 's|\\*\\*||g' | sed 's|^|// |g'; echo 'package saml') > saml.go"

```



## Overview

go:generate bash -c "(cat README.md | grep -E -v '^# SAML' | sed 's|^## ||g' | sed 's|\\*\\*||g' | sed 's|^|// |g'; echo 'package saml') > saml.go"

This file contains 3 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

