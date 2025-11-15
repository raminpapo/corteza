# log_level.go

## File Metadata
- **Path**: `server/vendor/github.com/brianvoe/gofakeit/v6/data/log_level.go`
- **Size**: 357 bytes
- **Language**: go
- **Lines**: 8

## Source Code

```go
package data

// LogLevels consists of log levels for several types
var LogLevels = map[string][]string{
	"general": {"error", "warning", "info", "fatal", "trace", "debug"},
	"syslog":  {"emerg", "alert", "crit", "err", "warning", "notice", "info", "debug"},
	"apache":  {"emerg", "alert", "crit", "error", "warn", "notice", "info", "debug", "trace1-8"},
}

```



## Overview

LogLevels consists of log levels for several types

This file contains 8 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

