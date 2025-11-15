# compound.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/exp/compound.go`
- **Size**: 499 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package exp

type compound struct {
	t   CompoundType
	rhs AppendableExpression
}

func NewCompoundExpression(ct CompoundType, rhs AppendableExpression) CompoundExpression {
	return compound{t: ct, rhs: rhs}
}

func (c compound) Expression() Expression { return c }

func (c compound) Clone() Expression {
	return compound{t: c.t, rhs: c.rhs.Clone().(AppendableExpression)}
}

func (c compound) Type() CompoundType        { return c.t }
func (c compound) RHS() AppendableExpression { return c.rhs }

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Types**: compound

**Functions**: NewCompoundExpression, Expression, Clone, Type, RHS

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

