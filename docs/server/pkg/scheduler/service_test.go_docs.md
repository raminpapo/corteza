# service_test.go

## File Metadata
- **Path**: `server/pkg/scheduler/service_test.go`
- **Size**: 1,153 bytes
- **Language**: go
- **Lines**: 62

## Source Code

```go
package scheduler

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/require"
	"go.uber.org/zap"

	"github.com/cortezaproject/corteza/server/pkg/eventbus"
)

type (
	mockEvent struct {
		rType string
		eType string
		match func(matcher eventbus.ConstraintMatcher) bool
	}
)

func (e mockEvent) ResourceType() string {
	return e.rType
}

func (e mockEvent) EventType() string {
	return e.eType
}

func (e mockEvent) Match(matcher eventbus.ConstraintMatcher) bool {
	if e.match == nil {
		return true
	}

	return e.match(matcher)
}

func TestMainServiceFunctions(t *testing.T) {
	r := require.New(t)

	const (
		loopInterval = time.Millisecond * 100
		actionWait   = loopInterval * 10
	)

	if gScheduler != nil {
		gScheduler.Stop()
		gScheduler = nil
	}

	Setup(zap.NewNop(), eventbus.New(), loopInterval)
	r.NotNil(gScheduler)
	r.False(gScheduler.Started())
	r.Equal(gScheduler, Service())
	Service().Start(context.Background())
	Service().OnTick(&mockEvent{}, &mockEvent{}, &mockEvent{}, &mockEvent{})
	time.Sleep(actionWait)
	r.True(gScheduler.Started())
	gScheduler.Stop()
	time.Sleep(actionWait)
	r.False(gScheduler.Started())
}

```



## Overview

This is a go file.

This file contains 62 lines of go code.

## Detailed Analysis

**Functions**: ResourceType, EventType, Match, TestMainServiceFunctions

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

