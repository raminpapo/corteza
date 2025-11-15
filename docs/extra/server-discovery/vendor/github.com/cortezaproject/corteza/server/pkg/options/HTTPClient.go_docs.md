# HTTPClient.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/options/HTTPClient.go`
- **Size**: 198 bytes
- **Language**: go
- **Lines**: 7

## Source Code

```go
package options

func (o *HTTPClientOpt) Defaults() {
	// just in case anyone used env var with the typo (before it was fixed)
	o.TlsInsecure = EnvBool("HTTP_CLIENT_TSL_INSECURE", o.TlsInsecure)

}

```



## Overview

This is a go file.

This file contains 7 lines of go code.

## Detailed Analysis

**Functions**: Defaults

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

