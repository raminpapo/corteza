# http_client.cue

## File Metadata
- **Path**: `server/app/options/http_client.cue`
- **Size**: 807 bytes
- **Language**: text
- **Lines**: 39

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

HTTPClient: schema.#optionsGroup & {
	title: "HTTP Client"
	// Explicitly define all variants to be 100% compaltible with old name
	handle: "http-client"

	// @todo remove explcitly defined expIdent and adjust the code
	expIdent: "HTTPClient"

	imports: [
		"\"time\"",
	]

	options: {
		tls_insecure: {
			type: "bool"
			description: """
				Allow insecure (invalid, expired TLS/SSL certificates) connections.

				[IMPORTANT]
				====
				We strongly recommend keeping this value set to false except for local development or demos.
				====
				"""
		}
		timeout: {
			type:        "time.Duration"
			description: "Default timeout for clients."

			defaultGoExpr: "30 * time.Second"
			defaultValue:  "30s"
		}
	}
}

```



## Overview

This is a text file.

This file contains 39 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

