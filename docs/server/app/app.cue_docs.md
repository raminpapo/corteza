# app.cue

## File Metadata
- **Path**: `server/app/app.cue`
- **Size**: 1,139 bytes
- **Language**: text
- **Lines**: 56

## Source Code

```text
package app

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
	"github.com/cortezaproject/corteza/server/app/options"
	"github.com/cortezaproject/corteza/server/system"
	"github.com/cortezaproject/corteza/server/compose"
	"github.com/cortezaproject/corteza/server/automation"
	"github.com/cortezaproject/corteza/server/federation"
)

corteza: schema.#platform & {
	"ident": "corteza"

	"options": [
		options.DB,
		options.HTTPClient,
		options.HTTPServer,
		options.RBAC,
		options.SCIM,
		options.SMTP,
		options.actionLog,
		options.apigw,
		options.auth,
		options.corredor,
		options.environment,
		options.eventbus,
		options.federation,
		options.limit,
		options.locale,
		options.log,
		options.messagebus,
		options.monitor,
		options.objectStore,
		options.provision,
		options.sentry,
		options.template,
		options.upgrade,
		options.waitFor,
		options.websocket,
		options.workflow,
		options.discovery,
		options.attachment,
		options.webapp,
	]

	// platform resources
	"resources": resources

	"components": [
		system.component,
		compose.component,
		automation.component,
		federation.component,
	]
}

```



## Overview

This is a text file.

This file contains 56 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

