# es.go

## File Metadata
- **Path**: `extra/server-discovery/pkg/options/es.go`
- **Size**: 1,135 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
package options

import (
	"github.com/cortezaproject/corteza/server/pkg/options"
	"strings"
)

type (
	EsOpt struct {
		Addresses            []string `env:"ES_ADDRESS"`
		Username             string   `env:"ES_USERNAME"`
		Password             string   `env:"ES_PASSWORD"`
		Secure               bool     `env:"ES_SECURE"`
		EnableRetryOnTimeout bool     `env:"ES_ENABLE_RETRY_ON_TIMEOUT"`
		MaxRetries           int      `env:"ES_MAX_RETRIES"`
		IndexInterval        int      `env:"ES_INDEX_INTERVAL"`
	}
)

func ES() (o *EsOpt, err error) {
	o = &EsOpt{}
	return o, func() error {
		o.Username = options.EnvString("ES_USERNAME", "")
		o.Password = options.EnvString("ES_PASSWORD", "")
		o.Secure = options.EnvBool("ES_SECURE", false)

		o.EnableRetryOnTimeout = options.EnvBool("ES_ENABLE_RETRY_ON_TIMEOUT", true)
		o.MaxRetries = options.EnvInt("ES_MAX_RETRIES", 5)
		o.IndexInterval = options.EnvInt("ES_INDEX_INTERVAL", 30)

		for _, a := range strings.Split(options.EnvString("ES_ADDRESS", "http://es:9200"), " ") {
			if a = strings.TrimSpace(a); a != "" {
				o.Addresses = append(o.Addresses, a)
			}
		}
		return nil
	}()
}

```



## Overview

This is a go file.

This file contains 38 lines of go code.

## Detailed Analysis

**Functions**: ES

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

