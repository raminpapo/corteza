# notification.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/compose/types/notification.go`
- **Size**: 250 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package types

type (
	EmailNotification struct {
		To                []string
		Cc                []string
		ReplyTo           string
		Subject           string
		ContentPlain      string
		ContentHTML       string
		RemoteAttachments []string
	}
)

```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

