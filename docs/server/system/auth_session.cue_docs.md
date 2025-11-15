# auth_session.cue

## File Metadata
- **Path**: `server/system/auth_session.cue`
- **Size**: 1,212 bytes
- **Language**: text
- **Lines**: 74

## Source Code

```text
package system

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

auth_session: {
	features: {
		labels: false
		paging: false
		sorting: false
		checkFn: false
	}

	model: {
		omitGetterSetter: true

		attributes: {
			id: {
				expIdent: "ID",
				goType: "string"
				dal: { length: 64 }
			}
			data:    {
				goType: "[]byte"
				dal: { type: "Blob" }
			}
			user_id: {
				goType: "uint64",
				ident: "userID",
				storeIdent: "rel_user"
				dal: { type: "Ref", refModelResType: "corteza::system:user", default: 0 }
			}
			remote_addr: {
				dal: {}
			}
			user_agent: {
				dal: {}
			}
			expires_at: schema.SortableTimestampField
			created_at: schema.SortableTimestampNowField
		}

		indexes: {
			"primary": { attribute: "id" }
			"expires_at": { attribute: "expires_at" }
		}
	}

	filter: {
		struct: {
			user_id: { goType: "uint64", ident: "userID", storeIdent: "rel_user" }
		}

		byValue: ["user_id"]
	}

	envoy: {
		omit: true
	}

	store: {
		api: {
			lookups: [
				{ fields: ["id"] },
			]

			functions: [
				{ expIdent: "DeleteExpiredAuthSessions" },
				{ expIdent: "DeleteAuthSessionsByUserID",  args: [ { ident: "userID",  goType: "uint64" } ] },
			]
		}
	}
}

```



## Overview

This is a text file.

This file contains 74 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

