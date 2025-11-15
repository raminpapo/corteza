# app_id.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/appengine/internal/app_id.go`
- **Size**: 679 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
// Copyright 2011 Google Inc. All rights reserved.
// Use of this source code is governed by the Apache 2.0
// license that can be found in the LICENSE file.

package internal

import (
	"strings"
)

func parseFullAppID(appid string) (partition, domain, displayID string) {
	if i := strings.Index(appid, "~"); i != -1 {
		partition, appid = appid[:i], appid[i+1:]
	}
	if i := strings.Index(appid, ":"); i != -1 {
		domain, appid = appid[:i], appid[i+1:]
	}
	return partition, domain, appid
}

// appID returns "appid" or "domain.com:appid".
func appID(fullAppID string) string {
	_, dom, dis := parseFullAppID(fullAppID)
	if dom != "" {
		return dom + ":" + dis
	}
	return dis
}

```



## Overview

Copyright 2011 Google Inc. All rights reserved.
Use of this source code is governed by the Apache 2.0
license that can be found in the LICENSE file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: parseFullAppID, appID

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

