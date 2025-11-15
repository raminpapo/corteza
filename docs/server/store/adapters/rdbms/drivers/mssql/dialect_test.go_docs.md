# dialect_test.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/drivers/mssql/dialect_test.go`
- **Size**: 2,469 bytes
- **Language**: go
- **Lines**: 136

## Source Code

```go
package mssql

import (
	"testing"

	"github.com/cortezaproject/corteza/server/store/adapters/rdbms/ddl"
	"github.com/stretchr/testify/assert"
)

func TestColumnFits(t *testing.T) {
	tcc := []struct {
		name     string
		target   *ddl.Column
		assert   *ddl.Column
		expected bool
	}{
		{
			name: "exact match (varchar)",
			target: &ddl.Column{
				Type: &ddl.ColumnType{
					Name: "varchar",
				},
			},
			assert: &ddl.Column{
				Type: &ddl.ColumnType{
					Name: "varchar",
				},
			},
			expected: true,
		},
		{
			name: "fits somewhere",
			target: &ddl.Column{
				Type: &ddl.ColumnType{
					Name: "varchar(max)",
				},
			},
			assert: &ddl.Column{
				Type: &ddl.ColumnType{
					Name: "decimal(1,2)",
				},
			},
			expected: true,
		},
		{
			name: "doesn't fit",
			target: &ddl.Column{
				Type: &ddl.ColumnType{
					Name: "decimal(1,2)",
				},
			},
			assert: &ddl.Column{
				Type: &ddl.ColumnType{
					Name: "varchar(max)",
				},
			},
			expected: false,
		},

		{
			name: "decimal fits",
			target: &ddl.Column{
				Type: &ddl.ColumnType{Name: "decimal(1,2)"},
			},
			assert: &ddl.Column{
				Type: &ddl.ColumnType{Name: "decimal(1,2)"},
			},
			expected: true,
		},

		{
			name: "decimal doesn't fit",
			target: &ddl.Column{
				Type: &ddl.ColumnType{Name: "decimal(1,2)"},
			},
			assert: &ddl.Column{
				Type: &ddl.ColumnType{Name: "decimal(2,3)"},
			},
			expected: false,
		},

		{
			name: "varchar fits",
			target: &ddl.Column{
				Type: &ddl.ColumnType{Name: "varchar(42)"},
			},
			assert: &ddl.Column{
				Type: &ddl.ColumnType{Name: "varchar(42)"},
			},
			expected: true,
		},

		{
			name: "varchar doesn't fit",
			target: &ddl.Column{
				Type: &ddl.ColumnType{Name: "varchar(42)"},
			},
			assert: &ddl.Column{
				Type: &ddl.ColumnType{Name: "varchar(84)"},
			},
			expected: false,
		},

		{
			name: "varchar(max) fits",
			target: &ddl.Column{
				Type: &ddl.ColumnType{Name: "varchar(max)"},
			},
			assert: &ddl.Column{
				Type: &ddl.ColumnType{Name: "varchar(42)"},
			},
			expected: true,
		},

		{
			name: "varchar(max) doesn't fit",
			target: &ddl.Column{
				Type: &ddl.ColumnType{Name: "varchar(42)"},
			},
			assert: &ddl.Column{
				Type: &ddl.ColumnType{Name: "varchar(max)"},
			},
			expected: false,
		},
	}

	d := mssqlDialect{}

	for _, c := range tcc {
		t.Run(c.name, func(t *testing.T) {
			out := d.ColumnFits(c.target, c.assert)
			assert.Equal(t, c.expected, out)
		})
	}

}

```



## Overview

This is a go file.

This file contains 136 lines of go code.

## Detailed Analysis

**Functions**: TestColumnFits

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

