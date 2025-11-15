# websocket.cue

## File Metadata
- **Path**: `server/app/options/websocket.cue`
- **Size**: 738 bytes
- **Language**: text
- **Lines**: 39

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

websocket: schema.#optionsGroup & {
	handle: "websocket"

	imports: [
		"\"time\"",
	]
	title: "Websocket server"

	options: {
		log_enabled: {
			type:        "bool"
			description: "Enable extra logging for authentication flows"
		}
		timeout: {
			type:        "time.Duration"
			description: "Time before `WsServer` gets timed out."

			defaultGoExpr: "15 * time.Second"
			defaultValue:  "15s"
		}
		ping_timeout: {
			type:          "time.Duration"
			defaultGoExpr: "120 * time.Second"
			defaultValue:  "120s"
		}
		ping_period: {
			type: "time.Duration"

			defaultGoExpr: "((120 * time.Second) * 9) / 10"
			defaultValue:  "119s"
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

