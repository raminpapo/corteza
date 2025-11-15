# operations.go

## File Metadata
- **Path**: `server/pkg/revisions/operations.go`
- **Size**: 274 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package revisions

type (
	Operation = string
)

const (
	unknown     Operation = ""
	Created               = "created"
	Updated               = "updated"
	SoftDeleted           = "soft-deleted"
	Undeleted             = "undeleted"
	HardDeleted           = "hard-deleted"
)

```



## Overview

This is a go file.

This file contains 14 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

