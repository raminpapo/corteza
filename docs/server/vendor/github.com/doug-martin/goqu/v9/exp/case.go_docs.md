# case.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/exp/case.go`
- **Size**: 1,714 bytes
- **Language**: go
- **Lines**: 78

## Source Code

```go
package exp

type (
	caseElse struct {
		result interface{}
	}
	caseWhen struct {
		caseElse
		condition interface{}
	}
	caseExpression struct {
		value         interface{}
		whens         []CaseWhen
		elseCondition CaseElse
	}
)

func NewCaseElse(result interface{}) CaseElse {
	return caseElse{result: result}
}

func (ce caseElse) Result() interface{} {
	return ce.result
}

func NewCaseWhen(condition, result interface{}) CaseWhen {
	return caseWhen{caseElse: caseElse{result: result}, condition: condition}
}

func (cw caseWhen) Condition() interface{} {
	return cw.condition
}

func NewCaseExpression() CaseExpression {
	return caseExpression{value: nil, whens: []CaseWhen{}, elseCondition: nil}
}

func (c caseExpression) Expression() Expression {
	return c
}

func (c caseExpression) Clone() Expression {
	return caseExpression{value: c.value, whens: c.whens, elseCondition: c.elseCondition}
}

func (c caseExpression) As(alias interface{}) AliasedExpression {
	return NewAliasExpression(c, alias)
}

func (c caseExpression) GetValue() interface{} {
	return c.value
}

func (c caseExpression) GetWhens() []CaseWhen {
	return c.whens
}

func (c caseExpression) GetElse() CaseElse {
	return c.elseCondition
}

func (c caseExpression) Value(value interface{}) CaseExpression {
	c.value = value
	return c
}

func (c caseExpression) When(condition, result interface{}) CaseExpression {
	c.whens = append(c.whens, NewCaseWhen(condition, result))
	return c
}

func (c caseExpression) Else(result interface{}) CaseExpression {
	c.elseCondition = NewCaseElse(result)
	return c
}

func (c caseExpression) Asc() OrderedExpression  { return asc(c) }
func (c caseExpression) Desc() OrderedExpression { return desc(c) }

```



## Overview

This is a go file.

This file contains 78 lines of go code.

## Detailed Analysis

**Functions**: NewCaseElse, Result, NewCaseWhen, Condition, NewCaseExpression, Expression, Clone, As, GetValue, GetWhens, GetElse, Value, When, Else, Asc, Desc

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

