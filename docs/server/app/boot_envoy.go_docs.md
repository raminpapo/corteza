# boot_envoy.go

## File Metadata
- **Path**: `server/app/boot_envoy.go`
- **Size**: 1,278 bytes
- **Language**: go
- **Lines**: 53

## Source Code

```go
package app

import (
	"context"

	automationEnvoy "github.com/cortezaproject/corteza/server/automation/envoy"
	composeEnvoy "github.com/cortezaproject/corteza/server/compose/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoyx"
	systemEnvoy "github.com/cortezaproject/corteza/server/system/envoy"
	"go.uber.org/zap"
)

func (app *CortezaApp) initEnvoy(ctx context.Context, log *zap.Logger) (err error) {
	// no-op - if envoy is already initialized
	if envoyx.Initialized() {
		return
	}

	// Init envoy
	svc := envoyx.New()
	envoyx.SetGlobal(svc)

	// Register all component decoders
	svc.AddDecoder(envoyx.DecodeTypeURI,
		composeEnvoy.YamlDecoder{},
		systemEnvoy.YamlDecoder{},
		automationEnvoy.YamlDecoder{},
	)
	svc.AddDecoder(envoyx.DecodeTypeStore,
		composeEnvoy.StoreDecoder{},
		systemEnvoy.StoreDecoder{},
		automationEnvoy.StoreDecoder{},
	)

	// Register all component encoders
	svc.AddEncoder(envoyx.EncodeTypeIo,
		composeEnvoy.YamlEncoder{},
		systemEnvoy.YamlEncoder{},
		automationEnvoy.YamlEncoder{},
	)
	svc.AddEncoder(envoyx.EncodeTypeStore,
		composeEnvoy.StoreEncoder{},
		systemEnvoy.StoreEncoder{},
		automationEnvoy.StoreEncoder{},
	)

	// - datasource encoders
	svc.AddEncoder(envoyx.EncodeTypeIo,
		composeEnvoy.CsvEncoder{},
	)

	return
}

```



## Overview

This is a go file.

This file contains 53 lines of go code.

## Detailed Analysis

**Functions**: initEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

