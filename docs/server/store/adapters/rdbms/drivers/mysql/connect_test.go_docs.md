# connect_test.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/drivers/mysql/connect_test.go`
- **Size**: 603 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package mysql

import (
	"testing"

	"github.com/cortezaproject/corteza/server/store/adapters/rdbms"
	"github.com/stretchr/testify/require"
)

func TestProcDataSourceName(t *testing.T) {
	var (
		req = require.New(t)
		c   *rdbms.ConnConfig
		err error
	)

	c, err = NewConfig("mysql://uid:@/dbname?parseTime=true")
	req.NoError(err)
	req.Contains(c.DataSourceName, "parseTime=true")
	req.Equal(c.DBName, "dbname")

	c, err = NewConfig("mysql+foo://uid:@/dbname")
	req.NoError(err)
	req.Contains(c.DataSourceName, "parseTime=true")
	req.Equal(c.DriverName, "mysql+foo")
	req.Equal(c.DBName, "dbname")
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: TestProcDataSourceName

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

