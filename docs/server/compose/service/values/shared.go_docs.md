# shared.go

## File Metadata
- **Path**: `server/compose/service/values/shared.go`
- **Size**: 903 bytes
- **Language**: go
- **Lines**: 35

## Source Code

```go
package values

import (
	"regexp"
	"time"
)

const (
	strBoolTrue     = "1"
	strBoolFalse    = "0"
	strBoolFalseAlt = ""

	datetimeInternalFormatDate = "2006-01-02"
	datetimeIntenralFormatTime = "15:04:05"
	datetimeInternalFormatFull = time.RFC3339

	fieldOpt_Datetime_onlyDate         = "onlyDate"
	fieldOpt_Datetime_onlyTime         = "onlyTime"
	fieldOpt_Datetime_onlyFutureValues = "onlyFutureValues"
	fieldOpt_Datetime_onlyPastValues   = "onlyPastValues"

	fieldOpt_Url_onlySecure = "onlySecure"
)

var (
	// value resembles something that can be true
	truthy = regexp.MustCompile(`^(t(rue)?|y(es)?|1)$`)

	// value resembles something that can be a reference
	refy = regexp.MustCompile(`^[1-9](\d*)$`)

	// value resembels something that can be parsed as ISO 8601
	isoDaty     = regexp.MustCompile(`^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}`)
	hasTimezone = regexp.MustCompile(`(Z|\+\d{2}:\d{2})$`)
)

```



## Overview

This is a go file.

This file contains 35 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

