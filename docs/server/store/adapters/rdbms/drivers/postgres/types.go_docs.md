# types.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/drivers/postgres/types.go`
- **Size**: 968 bytes
- **Language**: go
- **Lines**: 42

## Source Code

```go
package postgres

import (
	"database/sql"
	"database/sql/driver"
	"fmt"
	"time"

	"github.com/cortezaproject/corteza/server/pkg/dal"
	"github.com/cortezaproject/corteza/server/store/adapters/rdbms/drivers"
)

type (
	TypeTime struct{ *dal.TypeTime }
)

func (*TypeTime) MakeScanBuffer() any { return new(sql.NullTime) }

func (t *TypeTime) Decode(raw any) (any, bool, error) {
	dec, is := raw.(*sql.NullTime)
	if !is {
		return nil, false, fmt.Errorf("unexpected raw type %T for Time", raw)
	}

	if !dec.Valid {
		return time.Time{}, false, nil
	}

	//parsed, err := time.Parse(drivers.TimeLayout(t.Timezone, t.Precision), dec.String)
	//if err != nil {
	//	return time.Time{}, false, err
	//}

	// @todo should we gracefully handle other combinations of time&precision?
	//       maybe with Strict flag?

	return dec.Time.Format(drivers.TimeLayout(t.Timezone, t.Precision)), true, nil
}

func (t *TypeTime) Encode(val any) (driver.Value, error) {
	return val, nil
}

```



## Overview

This is a go file.

This file contains 42 lines of go code.

## Detailed Analysis

**Functions**: MakeScanBuffer, Decode, Encode

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

