# point.go

## File Metadata
- **Path**: `server/vendor/github.com/fogleman/gg/point.go`
- **Size**: 378 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package gg

import (
	"math"

	"golang.org/x/image/math/fixed"
)

type Point struct {
	X, Y float64
}

func (a Point) Fixed() fixed.Point26_6 {
	return fixp(a.X, a.Y)
}

func (a Point) Distance(b Point) float64 {
	return math.Hypot(a.X-b.X, a.Y-b.Y)
}

func (a Point) Interpolate(b Point, t float64) Point {
	x := a.X + (b.X-a.X)*t
	y := a.Y + (b.Y-a.Y)*t
	return Point{x, y}
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Types**: Point

**Functions**: Fixed, Distance, Interpolate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

