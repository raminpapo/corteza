# api_gateway.cue

## File Metadata
- **Path**: `server/app/options/api_gateway.cue`
- **Size**: 1,300 bytes
- **Language**: text
- **Lines**: 59

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

apigw: schema.#optionsGroup & {
	handle: "apigw"

	imports: [
		"\"time\"",
	]

	options: {
		enabled: {
			type:          "bool"
			defaultGoExpr: "true"
			description:   "Enable API Gateway"
		}
		debug: {
			type:        "bool"
			description: "Enable API Gateway debugging info"
		}
		log_enabled: {
			type:        "bool"
			description: "Enable extra logging"
		}
		profiler_enabled: {
			type:          "bool"
			defaultGoExpr: "true"
			description:   "Enable profiler"
		}
		profiler_global: {
			type:          "bool"
			defaultGoExpr: "false"
			description:   "Profiler enabled for all routes"
		}
		log_request_body: {
			type:        "bool"
			description: "Enable incoming request body output in logs"
		}
		proxy_enable_debug_log: {
			type:        "bool"
			description: "Enable full debug log on requests / responses - warning, includes sensitive data"
		}
		proxy_follow_redirects: {
			type:          "bool"
			defaultGoExpr: "true"
			description:   "Follow redirects on proxy requests"
		}
		proxy_outbound_timeout: {
			type:          "time.Duration"
			description:   "Outbound request timeout"
			defaultGoExpr: "time.Second * 30"
			defaultValue:  "30s"
		}
	}
	title: "API Gateway"
}

```



## Overview

This is a text file.

This file contains 59 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

