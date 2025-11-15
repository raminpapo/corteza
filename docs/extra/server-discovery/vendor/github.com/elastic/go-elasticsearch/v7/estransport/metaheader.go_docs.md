# metaheader.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/elastic/go-elasticsearch/v7/estransport/metaheader.go`
- **Size**: 1,115 bytes
- **Language**: go
- **Lines**: 64

## Source Code

```go
package estransport

import (
	"regexp"
	"runtime"
	"strings"
)

// HeaderClientMeta Key for the HTTP Header related to telemetry data sent with
// each request to Elasticsearch.
const HeaderClientMeta = "x-elastic-client-meta"

var metaReVersion = regexp.MustCompile("([0-9.]+)(.*)")

func initMetaHeader() string {
	var b strings.Builder
	var strippedGoVersion string
	var strippedEsVersion string

	strippedEsVersion = buildStrippedVersion(Version)
	strippedGoVersion = buildStrippedVersion(runtime.Version())

	var duos = [][]string{
		{
			"es",
			strippedEsVersion,
		},
		{
			"go",
			strippedGoVersion,
		},
		{
			"t",
			strippedEsVersion,
		},
		{
			"hc",
			strippedGoVersion,
		},
	}

	var arr []string
	for _, duo := range duos {
		arr = append(arr, strings.Join(duo, "="))
	}
	b.WriteString(strings.Join(arr, ","))

	return b.String()
}

func buildStrippedVersion(version string) string {
	v := metaReVersion.FindStringSubmatch(version)

	if len(v) == 3 && !strings.Contains(version, "devel") {
		switch {
		case v[2] != "":
			return v[1] + "p"
		default:
			return v[1]
		}
	}

	return "0.0p"
}

```



## Overview

This is a go file.

This file contains 64 lines of go code.

## Detailed Analysis

**Functions**: initMetaHeader, buildStrippedVersion

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

