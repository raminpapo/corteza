# RBAC.cue

## File Metadata
- **Path**: `server/app/options/RBAC.cue`
- **Size**: 1,202 bytes
- **Language**: text
- **Lines**: 43

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

RBAC: schema.#optionsGroup & {
	handle: "rbac"
	title:  "RBAC options"

	options: {
		log: {
			type:        "bool"
			description: "Log RBAC related events and actions"
		}
		service_user: {}
		bypass_roles: {
			defaultValue: "super-admin"
			description: """
				Space delimited list of role handles.
				These roles causes short-circuiting access control check and allowing all operations.
				System will refuse to start if check-bypassing roles are also listed as authenticated or anonymous auto-assigned roles.
				"""
		}
		authenticated_roles: {
			defaultValue: "authenticated"
			description: """
				Space delimited list of role handles.
				These roles are automatically assigned to authenticated user.
				Memberships can not be managed for these roles.
				System will refuse to start if roles listed here are also listed under anonymous roles
				"""
		}
		anonymous_roles: {
			defaultValue: "anonymous"
			description: """
				Space delimited list of role handles.
				These roles are automatically assigned to anonymous user.
				Memberships can not be managed for these roles.
				"""
		}
	}
}

```



## Overview

This is a text file.

This file contains 43 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

