# truncate.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/exp/truncate.go`
- **Size**: 357 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
package exp

// Options to use when generating a TRUNCATE statement
type TruncateOptions struct {
	// Set to true to add CASCADE to the TRUNCATE statement
	Cascade bool
	// Set to true to add RESTRICT to the TRUNCATE statement
	Restrict bool
	// Set to true to specify IDENTITY options, (e.g. RESTART, CONTINUE) to the TRUNCATE statement
	Identity string
}

```



## Overview

Options to use when generating a TRUNCATE statement

This file contains 11 lines of go code.

## Detailed Analysis

**Types**: TruncateOptions

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

