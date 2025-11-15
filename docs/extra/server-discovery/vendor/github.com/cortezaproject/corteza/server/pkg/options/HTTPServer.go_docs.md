# HTTPServer.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/options/HTTPServer.go`
- **Size**: 782 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package options

func (o *HttpServerOpt) Defaults() {
	if Environment().IsDevelopment() {
		// enable web console and remove username, password defaults
		// if this is explicitly via ENV, it will override these defaults
		o.WebConsoleEnabled = true
		o.WebConsoleUsername = ""
		o.WebConsolePassword = ""
	}
}

func (o *HttpServerOpt) Cleanup() {
	o.BaseUrl = CleanBase(o.BaseUrl)
	o.ApiBaseUrl = CleanBase(o.ApiBaseUrl)
	o.WebappBaseUrl = CleanBase(o.WebappBaseUrl)

	if o.WebappEnabled && o.ApiEnabled && (o.ApiBaseUrl == "/" || o.ApiBaseUrl == "") {
		// api base URL is still on root (empty string)
		// but webapps are enabled (that means, server also serves static files from WebappBaseDir)
		//
		// Let's be nice and move API to /api
		o.ApiBaseUrl = CleanBase("api")
	}
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: Defaults, Cleanup

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

