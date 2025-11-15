# driver_go110.go

## File Metadata
- **Path**: `server/vendor/github.com/ngrok/sqlmw/driver_go110.go`
- **Size**: 499 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
// +build go1.10

package sqlmw

import "database/sql/driver"

var _ driver.DriverContext = wrappedDriver{}

func (d wrappedDriver) OpenConnector(name string) (driver.Connector, error) {
	driver, ok := d.parent.(driver.DriverContext)
	if !ok {
		return wrappedConnector{
			parent:    dsnConnector{dsn: name, driver: d.parent},
			driverRef: &d,
		}, nil
	}
	conn, err := driver.OpenConnector(name)
	if err != nil {
		return nil, err
	}

	return wrappedConnector{parent: conn, driverRef: &d}, nil
}

```



## Overview

+build go1.10

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: OpenConnector

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

