# use_timer.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/internal/api_helpers/use_timer.go`
- **Size**: 346 bytes
- **Language**: go
- **Lines**: 7

## Source Code

```go
package api_helpers

// This flag is set by the CLI to activate the timer. It's put here instead of
// by the timer to discourage code from checking this flag. Only the code that
// creates the root timer should check this flag. Other code should check that
// the timer is not null to detect if the timer is being used or not.
var UseTimer bool

```



## Overview

This flag is set by the CLI to activate the timer. It's put here instead of
by the timer to discourage code from checking this flag. Only the code that
creates the root timer should check this flag. Other code should check that
the timer is not null to detect if the timer is being used or not.

This file contains 7 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

