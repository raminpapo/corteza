# canned_policies.go

## File Metadata
- **Path**: `server/pkg/actionlog/canned_policies.go`
- **Size**: 428 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
package actionlog

func MakeDebugPolicy() policyMatcher {
	return NewPolicyAll()
}

func MakeProductionPolicy() policyMatcher {
	return NewPolicyAll(
		NewPolicyAny(
			// Match all actions from automation
			NewPolicyMatchRequestOrigin(RequestOrigin_Automation),

			// Ignore debug actions
			NewPolicyNegate(NewPolicyMatchSeverity(Debug, Info)),
		),
	)
}

func MakeDisabledPolicy() policyMatcher {
	return NewPolicyNone()
}

```



## Overview

This is a go file.

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: MakeDebugPolicy, MakeProductionPolicy, MakeDisabledPolicy

## Related Files

- Test: [canned_policies_test.go](./canned_policies_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

