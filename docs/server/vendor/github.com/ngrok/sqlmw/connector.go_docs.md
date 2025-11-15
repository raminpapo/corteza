# connector.go

## File Metadata
- **Path**: `server/vendor/github.com/ngrok/sqlmw/connector.go`
- **Size**: 935 bytes
- **Language**: go
- **Lines**: 45

## Source Code

```go
// +build go1.10

package sqlmw

import (
	"context"
	"database/sql/driver"
)

type wrappedConnector struct {
	parent    driver.Connector
	driverRef *wrappedDriver
}

var (
	_ driver.Connector = wrappedConnector{}
)

func (c wrappedConnector) Connect(ctx context.Context) (conn driver.Conn, err error) {
	conn, err = c.driverRef.intr.ConnectorConnect(ctx, c.parent)
	if err != nil {
		return nil, err
	}

	return wrappedConn{intr: c.driverRef.intr, parent: conn}, nil
}

func (c wrappedConnector) Driver() driver.Driver {
	return c.driverRef
}

// dsnConnector is a fallback connector placed in position of wrappedConnector.parent
// when given Driver does not comply with DriverContext interface.
type dsnConnector struct {
	dsn    string
	driver driver.Driver
}

func (t dsnConnector) Connect(_ context.Context) (driver.Conn, error) {
	return t.driver.Open(t.dsn)
}

func (t dsnConnector) Driver() driver.Driver {
	return t.driver
}

```



## Overview

+build go1.10

This file contains 45 lines of go code.

## Detailed Analysis

**Types**: wrappedConnector, dsnConnector

**Functions**: Connect, Driver, Connect, Driver

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

