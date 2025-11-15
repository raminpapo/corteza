# parsers.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/system/types/parsers.go`
- **Size**: 1,101 bytes
- **Language**: go
- **Lines**: 48

## Source Code

```go
package types

import (
	"encoding/json"
)

func ParseApigwRouteMeta(ss []string) (p ApigwRouteMeta, err error) {
	p = ApigwRouteMeta{}
	return p, parseStringsInput(ss, p)
}

func ParseApigwfFilterParams(ss []string) (p ApigwFilterParams, err error) {
	p = ApigwFilterParams{}
	return p, parseStringsInput(ss, p)
}

func ParseTemplateMeta(ss []string) (p TemplateMeta, err error) {
	p = TemplateMeta{}
	return p, parseStringsInput(ss, &p)
}

func parseStringsInput(ss []string, p interface{}) (err error) {
	if len(ss) == 0 {
		return
	}

	return json.Unmarshal([]byte(ss[0]), &p)
}

func ParseAuthClientMeta(ss []string) (p *AuthClientMeta, err error) {
	p = &AuthClientMeta{}
	return p, parseStringsInput(ss, &p)
}

func ParseReportMeta(ss []string) (p *ReportMeta, err error) {
	p = &ReportMeta{}
	return p, parseStringsInput(ss, &p)
}

func ParseAuthClientSecurity(ss []string) (p *AuthClientSecurity, err error) {
	p = &AuthClientSecurity{}
	return p, parseStringsInput(ss, &p)
}

func ParseRoleMeta(ss []string) (p *RoleMeta, err error) {
	p = &RoleMeta{}
	return p, parseStringsInput(ss, &p)
}

```



## Overview

This is a go file.

This file contains 48 lines of go code.

## Detailed Analysis

**Functions**: ParseApigwRouteMeta, ParseApigwfFilterParams, ParseTemplateMeta, parseStringsInput, ParseAuthClientMeta, ParseReportMeta, ParseAuthClientSecurity, ParseRoleMeta

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

