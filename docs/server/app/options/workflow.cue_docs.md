# workflow.cue

## File Metadata
- **Path**: `server/app/options/workflow.cue`
- **Size**: 873 bytes
- **Language**: text
- **Lines**: 36

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

workflow: schema.#optionsGroup & {
	handle: "workflow"
	options: {
		register: {
			type:          "bool"
			defaultGoExpr: "true"
			description:   "Registers enabled and valid workflows and executes them when triggered"
		}
		exec_debug: {
			type:        "bool"
			description: "Enables verbose logging for workflow execution"
		}
		call_stack_size: {
			type:          "int"
			defaultGoExpr: "16"
			description:   "Defines the maximum call stack size between workflows"
		}
		stack_trace_enabled: {
			type:          "bool"
			defaultGoExpr: "true"
			description:   "Enables execution stack trace construction"
		}
		stack_trace_full: {
			type:          "bool"
			defaultGoExpr: "true"
			description:   "Forces the stack trace to record all steps"
		}
	}
	title: "Workflow"
}

```



## Overview

This is a text file.

This file contains 36 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

