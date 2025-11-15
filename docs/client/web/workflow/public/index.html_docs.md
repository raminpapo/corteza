# index.html

## File Metadata
- **Path**: `client/web/workflow/public/index.html`
- **Size**: 1,344 bytes
- **Language**: text
- **Lines**: 44

## Source Code

```text
<!DOCTYPE html>
<html data-color-mode="light" lang="en">
  <head>
    <!--
     base location is root by default for all webapps

     href value should be modified when app is placed under subdir
     -->
    <base href="/" />
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,initial-scale=1.0">
    <link rel="icon" id="favicon">
    <link rel="stylesheet" type="text/css" href="<%= BASE_URL %>custom.css">
    <link rel="preload" href="<%= BASE_URL %>config.js" as="script" />
    <title><%= FLAVOUR %></title>
    <style type="text/css">
      html {
        height: 100vh;
      }

      body {
        height: 100%;
      }
    </style>
  </head>
  <body id="workflow">
    <noscript>
      <strong>
        JavaScript is disabled in your browser!
      </strong>
      <p>
        We're sorry but Corteza doesn't work properly without JavaScript enabled.
        Please enable it to continue.
      </p>
    </noscript>
    <div id="app"></div>
    <!-- built files will be auto injected -->
    <script src="<%= BASE_URL %>config.js" type="text/javascript"></script>
    
    <!-- contains cdns that will be injected at the head of the page -->
    <script src="<%= BASE_URL %>code-snippets.js" type="text/javascript"></script>
  </body>
</html>

```



## Overview

This is a text file.

This file contains 44 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

