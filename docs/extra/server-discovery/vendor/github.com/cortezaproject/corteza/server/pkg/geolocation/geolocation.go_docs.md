# geolocation.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/geolocation/geolocation.go`
- **Size**: 684 bytes
- **Language**: go
- **Lines**: 35

## Source Code

```go
package geolocation

import (
	"database/sql/driver"
	"encoding/json"
	"github.com/cortezaproject/corteza/server/pkg/sql"
)

type (
	Geometry struct {
		Type        string    `json:"type"`
		Coordinates []float64 `json:"coordinates"`
	}

	Properties struct {
		Name string `json:"name"`
	}

	Full struct {
		Geometry   Geometry   `json:"geometry"`
		Properties Properties `json:"properties"`
	}
)

func Parse(ss []string) (m Full, err error) {
	if len(ss) == 0 {
		return
	}

	err = json.Unmarshal([]byte(ss[0]), &m)
	return
}

func (set *Full) Scan(src any) error          { return sql.ParseJSON(src, set) }
func (set Full) Value() (driver.Value, error) { return json.Marshal(set) }

```



## Overview

This is a go file.

This file contains 35 lines of go code.

## Detailed Analysis

**Functions**: Parse, Scan, Value

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

