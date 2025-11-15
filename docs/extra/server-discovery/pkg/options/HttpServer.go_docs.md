# HttpServer.go

## File Metadata
- **Path**: `extra/server-discovery/pkg/options/HttpServer.go`
- **Size**: 944 bytes
- **Language**: go
- **Lines**: 35

## Source Code

```go
package options

type (
	HttpServerOpt struct {
		Addr                   string `env:"HTTP_ADDR"`
		EnableHealthcheckRoute bool   `env:"HTTP_ENABLE_HEALTHCHECK_ROUTE"`
		EnableVersionRoute     bool   `env:"HTTP_ENABLE_VERSION_ROUTE"`
		BaseUrl                string `env:"HTTP_BASE_URL"`
		ApiBaseUrl             string `env:"HTTP_API_BASE_URL"`
	}
)

// HttpServer initializes and returns a HTTPServerOpt with default values
func HttpServer() (o *HttpServerOpt) {
	o = &HttpServerOpt{
		Addr:                   ":80",
		EnableHealthcheckRoute: true,
		EnableVersionRoute:     true,
		BaseUrl:                "/",
		ApiBaseUrl:             "/",
	}

	fill(o)

	// Function that allows access to custom logic inside the parent function.
	// The custom logic in the other file should be like:
	// func (o *HTTPServer) Defaults() {...}
	func(o interface{}) {
		if def, ok := o.(interface{ Defaults() }); ok {
			def.Defaults()
		}
	}(o)

	return
}

```



## Overview

This is a go file.

This file contains 35 lines of go code.

## Detailed Analysis

**Functions**: HttpServer, Defaults

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

