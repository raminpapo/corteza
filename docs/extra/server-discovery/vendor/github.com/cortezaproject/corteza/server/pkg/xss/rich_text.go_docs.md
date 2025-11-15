# rich_text.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/xss/rich_text.go`
- **Size**: 1,510 bytes
- **Language**: go
- **Lines**: 46

## Source Code

```go
package xss

import (
	"html"
	"regexp"

	"github.com/microcosm-cc/bluemonday"
)

var (
	p *bluemonday.Policy
)

func init() {
	// use standard html escaping policy
	p = bluemonday.UGCPolicy()

	// match only colors for html editor elements on style attr
	p.AllowAttrs("style").OnElements("span", "p")
	p.AllowStyles("color").Matching(regexp.MustCompile("(?i)^#([0-9a-f]{3,4}|[0-9a-f]{6}|[0-9a-f]{8})$")).Globally()
	p.AllowStyles("background-color").Matching(regexp.MustCompile("(?i)^#([0-9a-f]{3,4}|[0-9a-f]{6}|[0-9a-f]{8})$")).Globally()

	// allow text alignment
	p.AllowStyles("text-align").Matching(regexp.MustCompile("^(left|center|right|justify)$")).OnElements("span", "p")

	// allow checklists
	p.AllowAttrs("data-type").Matching(regexp.MustCompile("^(todo_list|todo_item)$")).OnElements("ul", "li")
	p.AllowAttrs("data-done").Matching(regexp.MustCompile("^(true|false)$")).OnElements("ul", "li")
	p.AllowAttrs("data-drag-handle").OnElements("li")
	p.AllowAttrs("contenteditable").OnElements("span", "div")
	p.AllowAttrs("class").Matching(regexp.MustCompile("^(todo-checkbox|todo-content)$"))

	// some link specifics we need; allow target but assure safety
	p.AllowAttrs("target").OnElements("a")
	p.AddTargetBlankToFullyQualifiedLinks(false)
}

// RichText assures safe HTML content
func RichText(in string) string {
	sanitized := p.Sanitize(in)

	// handle escaped strings and unescape them
	// all the dangerous chars should have been stripped
	// by now
	return html.UnescapeString(sanitized)
}

```



## Overview

This is a go file.

This file contains 46 lines of go code.

## Detailed Analysis

**Functions**: init, RichText

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

