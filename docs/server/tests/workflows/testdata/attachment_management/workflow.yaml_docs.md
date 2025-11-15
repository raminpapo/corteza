# workflow.yaml

## File Metadata
- **Path**: `server/tests/workflows/testdata/attachment_management/workflow.yaml`
- **Size**: 1,828 bytes
- **Language**: yaml
- **Lines**: 59

## Source Code

```yaml
workflows:
  attachments:
    enabled: true
    trace: true
    triggers:
      - enabled: true
        stepID: 10

    steps:
      - stepID: 10
        kind: expressions
        arguments:
          - { target: base64blackGif, value: "R0lGODlhAQABAIAAAAUEBAAAACwAAAAAAQABAAACAkQBADs=" }

      - stepID: 11
        kind: function
        ref: composeRecordsNew
        arguments:
          - { target: module,    type: Handle, value: "mod1" }
          - { target: namespace, type: Handle, value: "ns1" }
        results:
          - { target: attachable, expr: "record"  }


      # Store attachment from given string
      - stepID: 20
        kind: function
        ref: attachmentCreate
        arguments:
          - { target: content,   type: String,        expr:  "base64blackGif" }
          - { target: name,      type: String,        value: "black-from-base64-string.gif" }
          - { target: resource,  type: ComposeRecord, expr:  "attachable" }
          - { target: fieldName, type: String,        value: "f1" }
        results:
          - { target: storedAttBlackGif, expr: "attachment"  }

      # Load attachment
      - stepID: 30
        kind: function
        ref: attachmentLookup
        arguments:
          - { target: attachment, type: ID,      expr:  "storedAttBlackGif.ID" }
        results:
          - { target: loadedAttBlackGif, expr: "attachment"  }

      # Open attachment
      - stepID: 31
        kind: function
        ref: attachmentOpenOriginal
        arguments:
          - { target: attachment, type: "Attachment", expr: "storedAttBlackGif" }
        results:
          - { target: loadedContent, expr: "content"  }

    paths:
      - { parentID: 10, childID: 11 }
      - { parentID: 11, childID: 20 }
      - { parentID: 20, childID: 30 }
      - { parentID: 30, childID: 31 }

```



## Overview

This is a yaml file.

This file contains 59 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

