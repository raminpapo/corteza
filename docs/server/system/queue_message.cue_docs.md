# queue_message.cue

## File Metadata
- **Path**: `server/system/queue_message.cue`
- **Size**: 748 bytes
- **Language**: text
- **Lines**: 54

## Source Code

```text
package system

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

queue_message: {
	features: {
		labels: false
		checkFn: false
	}

	model: {
		omitGetterSetter: true

		attributes: {
		  id:        schema.IdField
		  queue:     {
		  	sortable: true
		  	dal: {}
		  }
		  payload:   {
		  	goType: "[]byte"
		  	dal: { type: "Blob" }
		  }
		  created:   schema.SortableTimestampNilField
		  processed: schema.SortableTimestampNilField
		}

		indexes: {
			"primary": { attribute: "id" }
		}
	}

	envoy: {
		omit: true
	}

	filter: {
		struct: {
			queue: {}
			processed: {goType: "filter.State", storeIdent: "processed"}
		}

		byValue: ["queue"]
		byNilState: ["processed"]
	}

	store: {
		api: {
			lookups: []
		}
	}
}

```



## Overview

This is a text file.

This file contains 54 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

