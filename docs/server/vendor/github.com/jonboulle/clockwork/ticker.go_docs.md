# ticker.go

## File Metadata
- **Path**: `server/vendor/github.com/jonboulle/clockwork/ticker.go`
- **Size**: 922 bytes
- **Language**: go
- **Lines**: 48

## Source Code

```go
package clockwork

import "time"

// Ticker provides an interface which can be used instead of directly using
// [time.Ticker]. The real-time ticker t provides ticks through t.C which
// becomes t.Chan() to make this channel requirement definable in this
// interface.
type Ticker interface {
	Chan() <-chan time.Time
	Reset(d time.Duration)
	Stop()
}

type realTicker struct{ *time.Ticker }

func (r realTicker) Chan() <-chan time.Time {
	return r.C
}

type fakeTicker struct {
	firer

	// reset and stop provide the implementation of the respective exported
	// functions.
	reset func(d time.Duration)
	stop  func()

	// The duration of the ticker.
	d time.Duration
}

func (f *fakeTicker) Reset(d time.Duration) {
	f.reset(d)
}

func (f *fakeTicker) Stop() {
	f.stop()
}

func (f *fakeTicker) expire(now time.Time) *time.Duration {
	// Never block on expiration.
	select {
	case f.c <- now:
	default:
	}
	return &f.d
}

```



## Overview

Ticker provides an interface which can be used instead of directly using
[time.Ticker]. The real-time ticker t provides ticks through t.C which
becomes t.Chan() to make this channel requirement definable in this
interface.

This file contains 48 lines of go code.

## Detailed Analysis

**Types**: Ticker, realTicker, fakeTicker

**Functions**: Chan, Reset, Stop, expire

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

